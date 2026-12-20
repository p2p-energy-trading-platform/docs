---
connie-title: Market Ticker Redis Hot Storage and Pub/Sub
---


---

connie-title: Market Ticker - Redis Hot Storage and Pub/Sub
---

# Redis Hot Storage and Pub/Sub

## 1. Introduction

Redis is the Market Ticker Service's low-latency storage and real-time distribution layer.

It provides two main capabilities:

1. **Latest candle storage:** Maintains the latest candle state for each market and timeframe.
2. **Real-time distribution:** Publishes candle updates through Redis Pub/Sub for API Gateway instances.

Redis is not the permanent historical source of truth. Finalized candle history is stored in TimescaleDB, while Redis provides fast snapshots and live notifications.

## 2. Redis Responsibilities

| Component | Responsibility |
|---|---|
| Redis key-value storage | Stores the latest candle state. |
| Redis Pub/Sub | Distributes candle updates to subscribed gateways. |
| Market Ticker | Calculates candles and manages their lifecycle. |
| API Gateway | Subscribes to updates and forwards them to WebSocket clients. |
| TimescaleDB | Stores finalized historical candles. |

Redis does not consume Kafka trades, calculate OHLCV values, manage WebSocket connections, or guarantee durable Pub/Sub delivery.

Separating storage from notification allows gateways to recover the latest state even when they miss earlier messages.

## 3. Redis Data Model

### 3.1 Latest Candle Key

The proposed key structure is:

```text
market-ticker:candle:{market_id}:{interval}
```

Examples:

```text
market-ticker:candle:BTC-USD:5m
market-ticker:candle:BTC-USD:15m
market-ticker:candle:ETH-USD:1h
```

Each key identifies the latest candle state for one market and timeframe. The naming convention must be aligned with existing GridX Redis conventions.

### 3.2 Stored Candle Structure

Redis stores the complete candle state rather than individual trade changes.

Illustrative JSON:

```json
{
  "market_id": "BTC-USD",
  "interval": "5m",
  "open_time": "2026-12-20T10:15:00Z",
  "close_time": "2026-12-20T10:20:00Z",
  "open": "87500.00",
  "high": "87650.00",
  "low": "87450.00",
  "close": "87600.00",
  "volume": "12.450",
  "trade_count": 38,
  "is_closed": false,
  "revision": 12
}
```

The final field names and data types must match the candle contract defined by the aggregation and API layers.

The `revision` field identifies newer versions of the same candle. It is comparable only within that candle's identity, represented by:

```text
market_id + interval + open_time
```

Full-state updates allow gateways to retrieve and forward consistent candle data without reconstructing OHLCV values.

## 4. Redis Pub/Sub Channel Design

### 4.1 Channel Naming

The proposed channel structure is:

```text
market-ticker:updates:{market_id}:{interval}
```

Examples:

```text
market-ticker:updates:BTC-USD:5m
market-ticker:updates:ETH-USD:1h
```

Each channel represents updates for one market and timeframe. Gateways subscribe only to channels required by their connected WebSocket clients.

### 4.2 Published Message

The ticker publishes the complete updated candle state.

Illustrative message:

```json
{
  "event": "candle.updated",
  "market_id": "BTC-USD",
  "interval": "5m",
  "revision": 13,
  "candle": {
    "open_time": "2026-12-20T10:15:00Z",
    "close_time": "2026-12-20T10:20:00Z",
    "open": "87500.00",
    "high": "87700.00",
    "low": "87450.00",
    "close": "87680.00",
    "volume": "13.120",
    "trade_count": 41,
    "is_closed": false
  }
}
```

The gateway forwards the update without performing candle calculations.

The event contract may distinguish:

| Event | Meaning |
|---|---|
| `candle.updated` | Active candle state changed. |
| `candle.closed` | Candle was finalized. |
| `candle.corrected` | Previously published candle was revised. |

These event names are proposed and must be agreed across the ticker and API Gateway. Finalized candles may also enter the dedicated Kafka pipeline for downstream persistence or cold storage.

## 5. Market Ticker Redis Update Lifecycle

When aggregation produces a new candle state, the ticker follows this sequence:

1. Consume an executed-trade event from Kafka.
2. Validate and deduplicate the trade.
3. Update the relevant candle.
4. Determine its lifecycle state.
5. Write the latest candle state to Redis.
6. Publish the corresponding Pub/Sub update.
7. Continue processing subsequent events.

### 5.1 Write Before Publish

The ticker should update the Redis key before publishing the corresponding notification. This allows a gateway receiving the notification to retrieve the latest state.

However, the write and publish are separate operations unless an explicit atomic mechanism is implemented.

For example, the state write may succeed while publication fails. The latest candle remains available in Redis, but connected gateways may miss the notification.

The implementation must handle this through retries, reconciliation, reconnect handling, and snapshot refreshes. Ordinary Redis commands must not be assumed to provide atomic write-and-publish behaviour.

Duplicate trades and unchanged candle states should not generate unnecessary publications.

## 6. Dynamic Redis Subscriptions

Each API Gateway instance maintains a local subscription registry based on its connected WebSocket clients.

A permanent subscription to every market and timeframe would generate unnecessary Redis traffic. Instead, gateways subscribe dynamically.

### 6.1 Local Reference Counting

The gateway maintains one Redis subscription per channel per instance, regardless of the number of local clients using it.

| Clients | Channel | Reference count |
|---|---|---:|
| A, B, C | BTC-USD:5m | 3 |
| D | ETH-USD:15m | 1 |

**Subscription lifecycle:**

- First client: Register the client and establish the Redis subscription.
- Additional clients: Reuse the existing subscription and increment the reference count.
- Client disconnects: Remove the client and decrement the count.
- Final client leaves: Unsubscribe from Redis and remove the registry entry.

An optional short unsubscribe grace period can reduce repeated subscription changes when clients frequently switch markets.

### 6.2 Subscription Sequence

When a new client subscribes, the gateway should:

1. Validate the requested market and timeframe.
2. Register the client locally.
3. Ensure the Redis subscription is active.
4. Retrieve the latest candle snapshot.
5. Synchronize the snapshot with incoming live updates.
6. Forward the snapshot and subsequent updates.

## 7. Snapshot and Live Update Synchronization

Redis Pub/Sub does not retain messages for disconnected subscribers. Therefore, a new client must retrieve the latest candle from Redis key-value storage.

A race condition can occur if an update arrives while the gateway is retrieving the snapshot.

The recommended approach is:

1. Activate the Redis subscription.
2. Buffer incoming updates temporarily.
3. Retrieve the latest candle snapshot.
4. Send the snapshot to the client.
5. Compare buffered updates against the snapshot revision.
6. Discard updates with equal or lower revisions.
7. Forward newer updates and resume normal delivery.

For the same candle identity:

- Higher revision: Newer state.
- Equal revision: Already-known state.
- Lower revision: Stale state.

This prevents older updates from overwriting newer snapshots. Revision semantics must be consistent with the aggregation implementation.

## 8. Multiple API Gateway Instances

API Gateway can run multiple replicas, each managing its own WebSocket connections and local subscription registry.

```mermaid
flowchart TD
    T[Market Ticker]
    R[(Redis)]
    G1[Gateway Instance 1]
    G2[Gateway Instance 2]
    G3[Gateway Instance 3]
    C1[Clients A and B]
    C2[Clients C and D]
    C3[Client E]

    T -->|Store latest state| R
    T -->|Publish updates| R
    R --> G1
    R --> G2
    R --> G3
    G1 --> C1
    G2 --> C2
    G3 --> C3
```

Each instance subscribes only to channels required by its own local clients. Reference counts are independent across replicas.

This avoids requiring shared in-memory WebSocket state between gateway instances.

## 9. Disconnection and Recovery

Redis Pub/Sub is transient. A gateway disconnected from Redis may miss updates and must not assume that reconnecting restores them.

**Gateway recovery:**

1. Detect the Redis connection failure.
2. Reconnect using the configured retry strategy.
3. Restore subscriptions required by active local clients.
4. Retrieve fresh candle snapshots.
5. Synchronize snapshots with incoming updates.
6. Resume WebSocket fanout.

**Ticker recovery:**

1. Re-establish the Redis connection.
2. Restore the latest candle state from recoverable processing state.
3. Update Redis with the current state.
4. Resume publishing updates.
5. Coordinate Kafka offsets and candle persistence.

The exact recovery and commit strategy must be defined alongside Kafka consumption and historical persistence. Redis must not be treated as the only durable recovery mechanism.

## 10. Persistence and Consistency

Redis should store the latest state required for active market snapshots, not an unbounded history of candles.

The implementation must define:

- Whether Redis persistence is enabled.
- Key expiration and cleanup policies.
- Whether eviction is permitted for latest candle keys.
- Memory limits and monitoring.
- How the ticker reconstructs state after restart.

Latest candle keys must not expire while they are required for active snapshots.

State writes and Pub/Sub notifications must be treated as separate operations. If a write succeeds but publication fails, gateways must be able to recover through snapshot refreshes.

Kafka offset management and candle persistence must prevent accepted trade events from being lost during recovery. Idempotent persistence and other consistency mechanisms should be selected as part of the implementation design.

TimescaleDB remains the historical source for finalized candle records.

## 11. Performance and Observability

The implementation should minimize unnecessary Redis operations:

- Maintain one latest-state key per market and timeframe.
- Reuse subscriptions for multiple local clients.
- Validate supported markets and intervals before subscribing.
- Avoid historical range queries against Redis.
- Publish complete but focused candle payloads.

Monitor the following metrics:

| Metric | Purpose |
|---|---|
| Redis connection status | Detect connectivity failures. |
| Command and write latency | Measure Redis performance. |
| Pub/Sub publish rate and failures | Monitor update distribution. |
| Active subscriptions | Track gateway channel usage. |
| Snapshot retrieval latency and failures | Measure snapshot availability. |
| Reconnection count | Identify unstable connections. |
| Redis memory usage | Monitor storage consumption. |

Use structured logs containing market, timeframe, operation, and error context without unnecessarily logging sensitive client information.

## 12. Testing Strategy

Validate the implementation through unit, integration, recovery, and multi-instance tests.

**Latest-state storage**

- Verify key naming and complete candle payload retrieval.
- Verify updates replace previous state.
- Verify markets and timeframes remain isolated.
- Verify revision handling.

**Pub/Sub and subscriptions**

- Verify publication reaches the correct channel.
- Verify multiple clients reuse one local subscription.
- Verify reference counts and final-client unsubscription.
- Verify unexpected WebSocket disconnections clean up subscriptions.

**Snapshot synchronization**

- Verify new clients receive the latest snapshot.
- Verify updates arriving during retrieval are buffered.
- Verify stale and duplicate revisions are discarded.
- Verify newer updates are forwarded.

**Recovery and scaling**

- Simulate Redis disconnection and restart.
- Verify reconnection, resubscription, and fresh snapshots.
- Run multiple gateway instances with overlapping subscriptions.
- Verify each instance maintains independent local reference counts.
- Verify clients recover without permanently stale candle state.

## 13. Implementation Contract Checklist

Before implementation, confirm:

- [ ] Redis key and channel naming conventions.
- [ ] Final candle payload and revision semantics.
- [ ] Candle lifecycle event names.
- [ ] Redis write and publication failure handling.
- [ ] Gateway subscription registry and reference counting.
- [ ] Snapshot and live-update synchronization.
- [ ] Reconnection and recovery behaviour.
- [ ] Persistence, expiration, and eviction configuration.
- [ ] Redis authentication, timeouts, and connection limits.
- [ ] Kafka offset and candle persistence coordination.

## 14. Summary

Redis provides two complementary capabilities within the Market Ticker architecture:

- **Key-value storage** maintains the latest candle state for snapshots.
- **Pub/Sub** distributes live candle updates to active API Gateway instances.

Dynamic subscriptions and local reference counting reduce unnecessary channel subscriptions. Snapshot synchronization and revision comparison prevent stale updates from replacing newer state. Reconnection and snapshot recovery compensate for transient Pub/Sub delivery.

TimescaleDB remains responsible for finalized historical candles, while Kafka provides the durable trade-processing pipeline.

This design keeps aggregation, historical persistence, real-time distribution, and WebSocket connection management within their appropriate components.
