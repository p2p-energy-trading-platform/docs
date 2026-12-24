---
connie-title: Market Ticker Architecture and Data Flow
---

# Architecture and data flow

## Repository baseline

Repository names refer to the `gridx-workspace/` directory. Paths in the evidence column are relative to the named repository. The review covers these local revisions. Verify deployed configuration separately.

| Repository and revision | Evidence | Consequence |
|---|---|---|
| `protobuf` (`1ca82db`), `go-sdk` (`252e7aa`) | `proto/gridx/trade/v1/trade_events.proto` and generated `gen/gridx/trade/v1/trade_events.pb.go`, release 2.5.1 | Use the generated fill message. No candle or market query contract exists yet. |
| `order-service` (`ffb41eb`) | `internal/messaging/kafka/{order_accepted,trade_executed}.go`, `internal/worker/state_consumer.go` and `internal/store/postgres/trades.go` | Orders carry a delivery slot. Order consumes fills as well as order updates, checks them against both orders and queues settlements. This supersedes the older [order Kafka plan](../order_service/05-kafka-contracts-and-outbox.md) for consumption. |
| `billing-wallet-service` (`7dbb7f3`) | `internal/domain/{money,settlement}.go` and `internal/store/postgres/outbox_repo.go` | Billing owns money movement. Its `billing.trade.settled` outbox entry describes a later step. Counting that too would double count fills. |
| `notification-service` (`a0b7b00`) | `src/config/schema.ts` and `src/consumer/decoders.ts` | Notifications independently decode `trade.executed`. Keep their offsets separate. |
| `gridx-infra` (`e3a3ecd`), `iot-ingestion-dispatch` (`454f8f8`) | Timescale bootstrap, Compose and IoT migrations | Reuse the service role and schema, the IoT Timescale connection pattern and the shared broker and cache. |
| `api-gateway` (`364d4b2`) | `src/websocket/{topics,subscriptions}.ts` and `src/features/iot/live.ts` | Extend the existing Fastify topic provider and gRPC client wiring. Market routes are absent. |
| `frontend-web` (`d37c788`) | `src/hooks/useTrade.ts`, `src/data/trade.ts` and `src/lib/realtime/client.ts` | The terminal generates candles locally. Its timeframe controls and reconnect flow are useful integration targets. |

The matching engine checkout (`505ac58`) predates the current trade contract. [Producer checks](02-kafka-trade-consumption.md) describe the gaps. Mobile still generates candles in `frontend-mobile/src/features/trade/hooks.ts`. Verify it separately after the API is stable. Neither checkout defines the wire format.

## Proposed flow

```mermaid
flowchart TD
    O["Order service"] -->|order.accepted| M["Matching engine"]
    M -->|order.state| O
    M --> T[("Kafka trade.executed")]
    T --> O
    O -->|SettleTrade| B["Billing and wallet"]
    T --> N["Notification service"]
    T --> A["Ticker consumer and finalizer"]
    A --> D[("TimescaleDB market_data")]
    D --> L["Ticker live publisher"]
    L --> R[("Redis recent candles and Pub/Sub")]
    R -->|Live updates| G["API gateway"]
    W["Web terminal"] -->|REST| G
    G -->|ListCandles| Q["Ticker query service"]
    Q --> D
    G -->|WebSocket| W
    D --> P["Ticker outbox relay"]
    P --> K[("Kafka market-candles")]
    K --> S["Archive sink"]
    S --> I[("MinIO")]
```

The consumer, finalizer, live publisher, outbox relay and query handler run in the same Go process. The arrows to and from the engine show the intended topic contract. The ticker never participates in matching, credit reservation, settlement, energy dispatch or the engine's recovery handshake.

## Trace a fill through the system

1. Order publishes an accepted order with `market_id.delivery_slot_start`. The matching engine copies the matched slot start into the proposed `TradeExecuted.delivery_slot_start` field on each fill. Two fills for the same order have different trade IDs. Buy and sell order updates describe the two sides of those fills.
2. Ticker validates the binary fill and updates all enabled windows in **one TimescaleDB transaction**. It saves trade identity, ordering fields and pending live updates together. Only then can the consumer acknowledge the record.
3. The live publisher refreshes recent Redis state and publishes full candle snapshots. Each gateway with local listeners forwards them. A chart initially loads and resynchronizes from committed rows, including the open candle.
4. After a window ends and the consumer catches up, the finalizer closes it and inserts a publication in the same transaction. An outbox relay sends the closed snapshot to Kafka. The archive sink batches records independently of the live path.

## Decisions that affect other teams

**Scope.** Trading one asset does not make delivery times interchangeable. Two executions at 10:15 UTC for different future slots can have different prices. This series intentionally combines them. Preserve the slot on the trade now. Defer per-slot aggregation, history and subscriptions until the [filtered chart](06-api-gateway-websocket-fanout.md) is introduced. Never truncate execution time to guess delivery time or construct a trading pair from grid IDs.

**Storage.** The [data pipeline plan](../data_pipelines/diagram_overview.md) places live data in Redis, history in TimescaleDB and archives in MinIO. Persisting open state as well as history adds a write per window per fill. It makes a restart after offset commit recoverable even during a Redis outage. Measure that cost before adding batching. The pipeline diagram uses provisional topic names. For input use the current order defaults `order.accepted` and `trade.executed`.

**Transport.** The [services overview](../../architecture/services-overview.md) also mentions gRPC streaming. This plan keeps the Redis Pub/Sub live path and uses unary gRPC for reads. Implement one live transport. Ticker owns SQL and cache layout. Gateway owns client authentication, validation, rate limits and fanout.
