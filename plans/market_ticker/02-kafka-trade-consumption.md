---
connie-title: Market Ticker Kafka Trade Consumption
---

# Consuming executed trades

## Input contract

Use `protobuf/proto/gridx/trade/v1/trade_events.proto` and the generated `github.com/p2p-energy-trading-platform/go-sdk/v2/gen/gridx/trade/v1` package. Decode the Kafka value with `proto.Unmarshal` into `tradev1.TradeExecuted`. No JSON envelope or schema registry framing is present in the order decoder.

| Setting | Value and status |
|---|---|
| Input | `KAFKA_TRADE_EXECUTED_TOPIC=trade.executed` in order and notification defaults |
| Group | Proposed `KAFKA_TRADE_CONSUMER_GROUP=market-ticker-service`. Sharing `order-service-updates` or `notification-service` would split records between unrelated consumers. |
| Record key | The [engine change plan](../matching-engine/proposed-engine-changes.md) proposes `trade_id` and a `trade.executed` message type header. Confirm on a real record. Decode identity from the value. |
| Partitions | Read all partitions. Unrelated fills in one candle may land on different partitions. Check actual counts and retention before deployment. |

## Proposed trade contract change

Append one field to `gridx.trade.v1.TradeExecuted` in `trade_events.proto`. Field 21 is unused in v2.5.1. The file already imports `google/protobuf/timestamp.proto`.

```protobuf
google.protobuf.Timestamp delivery_slot_start = 21;
```

The matching engine copies the matched orders' common `market_id.delivery_slot_start` into each new fill. Keep the same value on retries. Order enforces 30-minute slots starting at :00 or :30 UTC, so the end follows from the start. Never infer the slot from `executed_at`.

Keep the topic, message version and all existing field numbers. Existing binary consumers can read new messages without using field 21. With the updated SDK, an absent timestamp means the slot is unknown. Older records still count toward the platform-wide chart. Only fills with a known, valid slot can contribute to a future filtered view.

## Example fill

The following **protobuf text fixture** represents the first trade in the [worked example](03-candle-aggregation.md). Serialize it before sending. Its quantity, price, fee and grids follow `TestConsumeTradePersistsExecutionBeforeCommit` in `order-service/internal/worker/state_consumer_test.go`.

```text
event_id: "11111111-1111-4111-8111-111111111111"
trade_id: "22222222-2222-4222-8222-222222222222"
buy_order_id: "33333333-3333-4333-8333-333333333333"
sell_order_id: "44444444-4444-4444-8444-444444444444"
buyer_user_id: "55555555-5555-4555-8555-555555555555"
seller_user_id: "66666666-6666-4666-8666-666666666666"
buyer_grid_id: "grid01"
seller_grid_id: "grid02"
execution_price: 4600
grid_fee_per_kwh: 400
quantity: 2000
grid_rule_version: 7
executed_at { seconds: 1797761710 nanos: 0 }
```

This fixture works with the current schema. After adding field 21, append the following line to test a trade executed at 10:15:10 UTC for delivery from 12:00 to 12:30 UTC on 20 December 2026.

```text
delivery_slot_start { seconds: 1797768000 nanos: 0 }
```

## Validation and ownership

Mirror `order-service/internal/messaging/kafka/trade_executed.go` and `internal/domain/order.go`. Implement local validation using the shared SDK. Go's `internal` packages belong to their service.

| Fields | Rule |
|---|---|
| `event_id`, `trade_id`, both order IDs and both user IDs | Each must parse as a non-nil, 36-character UUID. Require different buy and sell orders and different users. |
| `executed_at` | Present, valid, nonzero protobuf Timestamp. Keep seconds and nanos for ordering. The fixture is 2026-12-20 10:15:10 UTC. |
| `delivery_slot_start` (proposed) | If present, check for a valid, nonzero Timestamp aligned to a UTC half-hour with zero nanos. Flag malformed slot metadata and treat the slot as unknown. Keep an otherwise valid execution in the platform-wide chart. |
| `quantity` | Positive `int64` Wh in multiples of `QuantityStepWH` (100 Wh). Count the fill once. |
| `execution_price`, `grid_fee_per_kwh` | Positive price and nonnegative fee in LKR minor units per kWh. Only the price enters OHLC. See `protobuf/proto/gridx/billing/v1/order_billing.proto`. |
| `buyer_grid_id`, `seller_grid_id`, `grid_rule_version` | String grid IDs and a `uint32` rule version describe the transfer. The order decoder copies the grids and does not require a positive version. None of these fields partitions the chart. |

Order checks ownership, slot equality, grid IDs, limits and remaining capacity against its database. Billing checks settlement. Ticker cannot reconstruct those decisions from a fill. Investigate discrepancies with those services without joining their private tables or silently subtracting rejected settlements.

## Processing one record

Follow `order-service/internal/messaging/kafka/clients.go` and `internal/worker/state_consumer.go`. Start with franz-go, `ReadCommitted`, `DisableAutoCommit`, `BlockRebalanceOnPoll` and `KeepControlRecords`. Use earliest retained data for an explicitly initialized new group. A lost offset on an established group requires a [recovery check](08-recovery-and-failure-handling.md).

1. Poll one record. A transaction control marker only advances the offset. Never decode it as a trade. Aborted application records must stay invisible.
2. Decode and validate. Persist malformed input in a restricted quarantine keyed by topic, partition and offset with stage, reason and original bytes. A failed quarantine write is a failed record.
3. In one transaction, associate `event_id` with `trade_id` and insert or compare the trade's immutable fields. A previously accepted identical fill with a different event UUID is still a duplicate. Persist the new association without changing candles. Quarantine reuse of an event ID for another trade or a trade ID with changed execution data.
4. For a new fill, lock and update its windows in a fixed order, mark live work pending and enqueue any closed corrections. Commit the [database transaction](05-timescaledb-historical-storage.md).
5. Call `CommitRecords` only after a durable outcome. On persistence or commit failure, rewind the local position to the failed record with its leader epoch while rebalances are blocked. Release with `AllowRebalance` on every poll path, back off and retry. After ownership changes let the assigned consumer resume from committed offsets.

Use bounded database and commit timeouts. Never commit a later offset over unfinished work. Database uniqueness handles concurrent replay during reassignment. Keep raw payloads and party identifiers out of logs, Redis and public responses.

## Producer compatibility gate

`matching-engine/include/gridx/matching/adapters/kafka/KafkaTopics.hpp` names `trade.executed`, but `matching-engine/docker-compose.yml` sets `KAFKA_TRADE_TOPIC=completed-trades`. Its `src/adapters/kafka/TradeEventMapper.cpp` sets an empty event ID and uses legacy grid-zone setters. An empty ID fails both current order and notification validation.

Before enabling real ingestion, align producer configuration and generated SDK fields. Verify UUIDs, stable trade IDs across retries, units, timestamp, key and transaction behavior with a captured test fill accepted by all three consumers. Until then, use serialized fixtures on an isolated test topic. Do not subscribe to both topic names or relax validation to support the old mapper.
