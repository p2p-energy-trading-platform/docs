---
connie-title: Market Ticker Architecture
---

# Market ticker service

The ticker will show traders how much electricity changed hands on GridX and at what price. Each time window has one candle showing the opening, highest, lowest and closing prices and the volume traded (OHLCV). It also counts fills. A fill is one execution between a buy order and a sell order.

For example, a 2,000 Wh fill at 4,600 minor units per kWh adds **2 kWh at 46.00 LKR/kWh**. A buyer grid fee of 400 adds 4.00 LKR/kWh to the buyer's cost. The chart still shows 46.00. Billing settlement and physical meter readings do not change the execution price.

## Scope of the first chart

- **Option 1 · Platform-wide chart (initial release).** Group electricity trades across all grids and 30-minute delivery slots by `executed_at`. Label the chart “All delivery slots”. Selecting a slot on the order form leaves the chart unchanged.
- **One candle per interval and UTC start.** The proposed intervals match the web terminal. Each fill updates `1m`, `5m`, `15m`, `1h`, `4h` and `1d`. A window includes its start and excludes its end. Leave gaps where there were no trades.
- **One source of fills.** Consume binary `gridx.trade.v1.TradeExecuted` on `trade.executed` in a separate Kafka group. Count a `trade_id` once, even if both orders are updated or the event is redelivered.
- **One read path for clients.** The API gateway serves chart history and current state through a proposed ticker gRPC query. Redis Pub/Sub supplies best-effort updates to the gateway's existing WebSocket. Recover missed updates by refetching the chart.

## What exists and what changes

| Available today | Work proposed here |
|---|---|
| Shared trade protobuf, Go SDK, order and notification consumers | Build `market-ticker-service` and verify the engine produces compatible records. |
| TimescaleDB with `market_data`, Redis and Kafka | Add ticker migrations, a durable record of processed trades, recent candle cache and live channels. |
| Gateway WebSocket protocol and web chart with generated sample candles | Add a market topic provider, history RPC and REST route. Replace mock candles and currency labels in web. |
| Kafka Connect and MinIO | Publish closed candles to `market-candles` and provision a separate archival sink. |

**Option 2 · Slot-specific chart (later).** The [same chart component](06-api-gateway-websocket-fanout.md) can later offer a choice between all delivery slots and one selected slot. Both views keep execution time on the horizontal axis. To preserve the information needed for that filter, add only [`delivery_slot_start` to each trade](02-kafka-trade-consumption.md) now. The initial release has no slot selector or per-slot candles.

## Implementation guide

| Document | Question it answers |
|---|---|
| [01 · Architecture and data flow](01-architecture-and-data-flow.md) | Who owns each step and which repositories already support it? |
| [02 · Kafka trade consumption](02-kafka-trade-consumption.md) | How do we validate a fill and when can the offset advance? |
| [03 · Candle aggregation](03-candle-aggregation.md) | How do out-of-order, duplicate and late trades change a candle? |
| [04 · Redis and Pub/Sub](04-redis-hot-storage-and-pubsub.md) | How do recent candles and live notifications stay in sync? |
| [05 · TimescaleDB and history](05-timescaledb-historical-storage.md) | What is persisted together and how is history paged? |
| [06 · Gateway and web](06-api-gateway-websocket-fanout.md) | How does the terminal subscribe, load and refresh a chart? |
| [07 · Backpressure](07-slow-client-and-backpressure.md) | What happens when a client or dependency falls behind? |
| [08 · Recovery](08-recovery-and-failure-handling.md) | What survives a crash and how does replay work? |
| [09 · Tests and observability](09-testing-and-observability.md) | How do we prove correctness and detect gaps? |
| [10 · Rollout](10-production-readiness.md) | What must be provisioned and verified before release? |
| [11 · Go service layout](11-service-folder-structure.md) | Where does each responsibility belong in the new repository? |
