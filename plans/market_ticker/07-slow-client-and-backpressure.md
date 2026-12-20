---
connie-title: Market Ticker Slow Client Handling and Backpressure
---


# Slow Client Handling and Backpressure

## 1. Introduction

The API Gateway distributes frequent candle updates to frontend clients through WebSocket connections.

Some clients may have slow networks, limited processing capacity, background browser tabs or temporary connectivity issues.

When updates arrive faster than a client can receive them, pending messages accumulate. Unbounded queues can increase memory consumption, delivery latency and gateway instability.

The proposed solution uses:

- Bounded outbound queues per WebSocket client.
- Latest-state coalescing for pending candle updates.
- Independent WebSocket writers.
- Write timeouts and disconnection of persistently unhealthy clients.

**A slow client must not block Redis message processing, candle aggregation or other WebSocket clients.**

## 2. The Slow Client Problem

Consider a client subscribed to `BTC-USD:5m`.

The gateway receives successive candle revisions:

```text
Revision 10 → Revision 11 → Revision 12
            → Revision 13 → Revision 14
```

If the client cannot receive updates quickly enough, its outbound queue accumulates outdated revisions.

Since each update contains the complete candle state, delivering every intermediate revision is unnecessary for the live chart. The client generally needs the newest available state.

Unbounded queues introduce:

| Problem | Impact |
|---|---|
| Queue growth | Increased memory consumption. |
| Delivery latency | Clients receive outdated states. |
| Resource exhaustion | Gateway instability. |
| Slow writes | Delivery workers remain occupied. |
| Delayed cleanup | Disconnected clients retain resources. |

## 3. Proposed Architecture

Each client receives an independent outbound delivery path.

```mermaid
flowchart TD
    R[Redis Pub/Sub Update]
    G[API Gateway Message Router]
    S[Local Subscriber Registry]

    A[Client A Queue] --> WA[Writer A]
    B[Client B Queue] --> WB[Writer B]
    C[Client C Queue] --> WC[Writer C]

    R --> G --> S
    S --> A
    S --> B
    S --> C
```

The Redis message-processing component must not wait for individual WebSocket writes.

## 4. Bounded Per-Client Queues

Each WebSocket connection maintains its own bounded outbound queue.

If Client A becomes slow, only its queue is affected. Other clients continue receiving updates independently.

Queue capacity must be configurable and determined through load testing.

Consider:

- Maximum expected update frequency.
- Average message size.
- Concurrent connections.
- Available gateway memory.
- Expected network latency.

Both message count and memory consumption should be bounded.

When a queue reaches capacity, the gateway applies the latest-state coalescing policy rather than allowing unlimited growth.

## 5. Latest-State Coalescing

The Market Ticker publishes complete candle states. Therefore, the gateway can replace older pending updates with newer states for the same candle.

For example:

```text
Pending:
BTC-USD:5m Revision 10
BTC-USD:5m Revision 11
BTC-USD:5m Revision 12
BTC-USD:5m Revision 13

After coalescing:
BTC-USD:5m Revision 13
```

### 5.1 Candle identity

Coalescing uses:

```text
market_id + interval + open_time
```

Updates belonging to different candle identities must remain separate.

For example:

```text
BTC-USD:5m:10:15
BTC-USD:15m:10:00
ETH-USD:5m:10:15
```

### 5.2 Revision comparison

| Pending revision | Incoming revision | Action |
|---:|---:|---|
| 10 | 11 | Replace pending state. |
| 11 | 11 | Ignore duplicate. |
| 12 | 11 | Ignore stale update. |
| 12 | 13 | Replace pending state. |

This prevents delayed older messages from replacing newer pending states.

### 5.3 Why coalescing works

A complete candle update already contains the latest:

- Open, high, low and close prices.
- Volume and trade count.
- Candle lifecycle state.

The frontend can update its existing candle using candle identity and revision without processing every intermediate version.

## 6. Trade Events Must Never Be Coalesced

Latest-state coalescing applies only to pending outbound WebSocket candle updates.

| Data type | Handling |
|---|---|
| Kafka executed-trade events | Preserve processing and ordering requirements. |
| Candle aggregation input | Process accepted trade events. |
| Redis latest candle state | Maintain the latest valid state. |
| Redis Pub/Sub notifications | Transient update distribution. |
| Pending WebSocket updates | Coalesce older states for the same candle. |
| Finalized historical candles | Persist according to historical storage requirements. |

The Market Ticker Service must never discard executed trades because a frontend client is slow.

Candle aggregation and persistence must remain independent of WebSocket delivery.

## 7. Independent WebSocket Writers

The Redis message reader should not directly perform blocking WebSocket writes.

The proposed delivery flow is:

1. Redis publishes a candle update.
2. Gateway receives and validates the message.
3. Local subscriber registry identifies matching clients.
4. Each client's outbound queue receives the update.
5. The queue accepts, coalesces or rejects it according to policy.
6. An independent WebSocket writer delivers the pending state.

A slow writer must not block other clients or the Redis message-processing loop.

The implementation must also follow the WebSocket library's concurrency requirements, including restrictions on simultaneous writes to one connection.

## 8. Write Timeouts and Unhealthy Clients

Each WebSocket write should have a configurable timeout to prevent indefinitely blocked writers.

Repeated write timeouts, consistently full queues, excessive queue age and failed heartbeat checks can indicate an unhealthy client.

When a client is persistently unhealthy:

1. Mark the connection for closure.
2. Stop accepting additional outbound messages.
3. Close the WebSocket connection.
4. Remove it from the connection registry and subscriber groups.
5. Decrement Redis channel reference counts.
6. Unsubscribe from channels with no remaining local subscribers.
7. Release queues and client resources.

The frontend can reconnect and resubscribe when connectivity recovers.

## 9. Finalized Candle Protection

Coalescing must preserve the newest valid candle state, particularly when a candle becomes finalized.

Example:

```text
BTC-USD:5m Revision 13 - Active
BTC-USD:5m Revision 14 - Finalized
```

An older active revision must never replace a newer finalized state.

The gateway should:

- Compare revisions for the same candle identity.
- Preserve the newest valid state.
- Reject stale active updates.
- Support newer correction revisions when permitted by the late-trade policy.

Finalized candle correction semantics must align with the Market Ticker Service contract.

## 10. Multiple Subscriptions and Queue Management

A client may subscribe to several markets and timeframes:

```text
Client A
  ├── BTC-USD:5m
  ├── BTC-USD:15m
  └── ETH-USD:1h
```

Pending updates must be managed independently by candle identity.

The queue design should support:

- Bounded total pending messages and bytes.
- Coalescing by candle identity.
- Revision comparison.
- Fair delivery across subscribed markets.
- Cleanup when subscriptions are removed.

A busy market should not indefinitely prevent updates for other subscriptions.

Queues should be released after normal disconnection, unexpected disconnection, timeout-driven closure or gateway shutdown. The implementation must avoid goroutine leaks and stale subscriber references.

## 11. Observability

Suggested metrics:

| Metric | Purpose |
|---|---|
| Active WebSocket connections | Monitor connected clients. |
| Outbound queue depth and bytes | Track pending data and memory. |
| Queue overflow count | Detect slow consumers. |
| Coalesced update count | Measure replaced pending states. |
| WebSocket write latency | Monitor delivery performance. |
| Write timeout count | Detect stalled connections. |
| Oldest pending message age | Identify excessive delays. |
| Stale update count | Monitor revision filtering. |
| Slow-client disconnections | Track unhealthy connection cleanup. |
| Gateway memory usage | Detect resource pressure. |

## 12. Testing Strategy

Testing should cover:

**Queue management**

- Verify independent client queues and enforced capacity.
- Verify memory limits and cleanup.
- Confirm overflow does not block Redis processing.

**Coalescing**

- Verify newer revisions replace older pending states.
- Verify different candle identities remain separate.
- Verify duplicate and stale revisions are ignored.
- Verify finalized states cannot be replaced by stale active updates.
- Verify permitted correction revisions.

**WebSocket delivery**

- Simulate slow clients and write timeouts.
- Confirm healthy clients continue receiving updates.
- Verify unhealthy-client disconnection and cleanup.

**Load and end-to-end testing**

- Test concurrent connections, update frequency and multiple subscriptions.
- Monitor memory, queue growth and delivery latency.
- Confirm Kafka consumption, candle aggregation and Redis updates continue during slow-client conditions.
- Confirm historical persistence remains independent of WebSocket delivery.

## 13. Implementation Checklist

- [ ] Queue capacity per client and gateway instance.
- [ ] Maximum pending bytes and message count.
- [ ] Queue overflow and coalescing policies.
- [ ] Candle identity and revision comparison rules.
- [ ] Finalized candle protection.
- [ ] Independent WebSocket writer implementation.
- [ ] Write timeout and unhealthy-client thresholds.
- [ ] Connection and queue cleanup.
- [ ] Fair delivery across multiple subscriptions.
- [ ] Metrics and load-testing targets.

## 14. Summary

The proposed design isolates slow WebSocket clients through bounded per-client queues, latest-state coalescing and independent writers.

Write timeouts and unhealthy-client disconnection prevent stalled connections from consuming resources indefinitely.

Most importantly, backpressure applies only to outbound candle updates. Kafka executed-trade events must continue to be processed, and candle aggregation and historical persistence must remain independent of frontend delivery performance.
