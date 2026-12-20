---
connie-title: Market Ticker Recovery and Failure Handling
---


# Recovery and Failure Handling

## 1. Introduction

The Market Ticker architecture depends on several components:

- Matching Engine and Kafka.
- Market Ticker Service.
- Redis and TimescaleDB.
- Finalized-candle Kafka pipeline and MinIO.
- API Gateway and WebSocket clients.

Failures in these components can interrupt different parts of the market-data pipeline.

The recovery architecture must ensure that executed trades remain recoverable, candle state can be reconstructed, finalized candles can be persisted, and clients can retrieve the latest market state after interruptions.

This document covers end-to-end recovery. Component-specific behaviour is described in documents `02` through `07`.

## 2. Reliability Objectives

The architecture must satisfy five objectives:

1. **No silent trade loss:** Executed trades remain recoverable through Kafka retention and replay.
2. **Consistent candle reconstruction:** Active and finalized candle state can be restored without double-counting trades.
3. **Recoverable delivery:** Gateways and frontend clients can reconnect and retrieve fresh snapshots.
4. **Reliable persistence:** Failed finalized-candle writes remain recoverable and retryable.
5. **Independent recovery:** A delivery-layer failure must not unnecessarily stop trade consumption or aggregation.

## 3. Failure Domains and Data Ownership

| Component | Responsibility | Recovery mechanism |
|---|---|---|
| Kafka executed-trade topic | Durable trade events | Retained events and replay |
| Market Ticker | Aggregation and candle lifecycle | Checkpoints and Kafka replay |
| Redis | Latest mutable candle state | Reconstructed ticker state |
| Redis Pub/Sub | Live notifications | Resubscription and snapshots |
| TimescaleDB | Historical finalized candles | Durable retries and replay where applicable |
| Finalized-candle Kafka topic | Downstream event handoff | Kafka retention and replay |
| Cold-storage sink | Archive processing | Recoverable offsets/checkpoints |
| MinIO | Archived candle data | Verified stored objects |
| API Gateway | WebSocket delivery | Resubscription and snapshots |

### 3.1 Source-of-truth boundaries

- **Kafka executed trades:** Durable input stream for reconstructing candle calculations.
- **Redis:** Latest candle state, not permanent historical storage.
- **TimescaleDB:** Finalized historical candle records.
- **Finalized-candle Kafka topic:** Durable handoff to downstream consumers.
- **Redis Pub/Sub:** Transient notifications, not a durable event log.

Losing a Pub/Sub message must not mean losing an executed trade or historical candle.

## 4. Kafka Consumer Failure and Recovery

### 4.1 Consumer failure

If the Market Ticker consumer crashes:

1. Kafka retains uncommitted events.
2. The consumer group detects the failure.
3. Partitions are reassigned.
4. Replacement consumers resume from committed offsets.
5. Previously processed but uncommitted events may be replayed.
6. Deduplication prevents repeated aggregation effects.

The system must support at-least-once event processing. Exactly-once business effects must not be assumed automatically.

### 4.2 Offset coordination

Committing an offset before its processing effects are recoverable can permanently lose candle data.

The implementation must coordinate offset commits with durable processing state.

Possible approaches include:

- Persisting checkpoints with associated Kafka offsets.
- Coordinating processing state and offsets where supported.
- Replaying from an earlier safe position with idempotent processing.
- Using an equivalent durable recovery mechanism.

The selected strategy must ensure that committed events are represented in recoverable state.

### 4.3 Consumer rebalancing

During rebalancing, consumers must safely finish or abandon in-flight processing without committing unsafe offsets. New owners must resume from recoverable positions.

Partitioning by market identifier helps preserve per-market processing order.

See `02-kafka-trade-consumption.md` for detailed requirements.

## 5. Market Ticker Restart Recovery

The ticker must restore active candle state, processed-event deduplication information, revisions and the associated Kafka processing position.

Two complementary recovery mechanisms are proposed.

**Durable checkpoints**

- Periodically persist active aggregation state.
- Record the associated Kafka position.
- Validate checkpoint consistency before restoration.
- Resume from the corresponding safe offset.

**Kafka replay**

- Reconstruct candle state from retained executed-trade events.
- Apply duplicate detection.
- Rebuild aggregation state from a safe offset.

Checkpoints reduce replay time, while Kafka replay provides a reconstruction mechanism when checkpoints are missing or invalid.

### 5.1 Recovery sequence

1. Start the ticker.
2. Load the latest valid checkpoint, if available.
3. Validate checkpoint state and Kafka position.
4. Restore active candles and deduplication information.
5. Determine the safe replay offset.
6. Resume Kafka consumption.
7. Apply replayed events idempotently.
8. Refresh latest candle state in Redis.
9. Resume live publication and finalized-candle processing.

The ticker must never resume from an offset that skips events not reflected in its restored state.

## 6. Redis Failure and Recovery

Redis supports latest candle storage and Pub/Sub distribution. These functions must be handled separately.

### 6.1 Redis outage

A Redis outage may interrupt:

- Latest candle state writes.
- Live update publication.
- Gateway subscriptions.
- Frontend live delivery.

However, it must not automatically result in losing the Kafka trade stream.

The ticker may continue processing only if its durability and buffering strategy can safely preserve the effects of processed events.

A successful Redis write does not guarantee Pub/Sub delivery, and successful publication does not guarantee that every gateway received the message.

### 6.2 Recovery sequence

1. Ticker reconnects to Redis.
2. Latest candle state is restored from recoverable aggregation state.
3. Redis keys are refreshed with valid state.
4. Pub/Sub publication resumes.
5. Gateways reconnect and recreate subscriptions.
6. Gateways retrieve fresh snapshots.
7. Frontend clients resume receiving live updates.

Old Redis keys must not automatically be assumed correct after an outage.

Redis recovery must not depend on replaying missed Pub/Sub messages.

## 7. TimescaleDB Failure and Recovery

TimescaleDB stores finalized historical candles.

A database outage may interrupt historical queries and finalized-candle writes.

### 7.1 Persistence protection

Failed writes must remain recoverable rather than being silently discarded.

The persistence mechanism should support:

- Durable pending-write storage.
- Bounded retries and exponential backoff.
- Idempotent database writes.
- Retry limits and alerting.
- Monitoring of pending backlog and oldest pending candle.

An in-memory retry queue alone is insufficient for prolonged outages or process restarts.

### 7.2 Recovery sequence

1. Re-establish the database connection.
2. Verify schema and table availability.
3. Resume pending finalized-candle writes.
4. Apply writes idempotently.
5. Monitor backlog reduction.
6. Restore normal historical query availability.

If historical data is unavailable, the API must return a clear error rather than presenting incomplete results as complete. Latest Redis state may remain available independently.

See `05-timescaledb-historical-storage.md`.

## 8. Finalized-Candle and Cold-Storage Recovery

Finalized candles have two destinations:

- TimescaleDB for historical queries.
- Kafka for downstream cold-storage processing.

These operations are not automatically atomic.

For example, a candle may be written to TimescaleDB before the ticker crashes without publishing its Kafka event. The reverse situation is also possible.

### 8.1 Consistency strategy

The implementation must explicitly coordinate both destinations.

Possible approaches include:

- Transactional outbox.
- Durable finalized-candle event stream with independent consumers.
- Reconciliation between TimescaleDB and archived events.

A stable candle identity should be used:

`(market_id, interval, open_time)`

Where corrections are supported, revisions must also be preserved. Database writes and sink processing must be idempotent.

### 8.2 Cold-storage recovery

If the Kafka-to-MinIO sink becomes unavailable:

1. Kafka retains pending finalized-candle events.
2. The sink retries or pauses failed processing.
3. Processing resumes from a recoverable offset or checkpoint.
4. Replayed events are handled idempotently.
5. Successful archival is verified.

Historical data must not be removed under a retention policy until its archive has been successfully verified.

## 9. API Gateway and Frontend Recovery

### 9.1 Gateway recovery

After a gateway restart or Redis interruption:

1. Re-establish the Redis connection.
2. Restore subscriptions required by local clients.
3. Retrieve fresh candle snapshots.
4. Synchronize snapshots with incoming live updates.
5. Resume WebSocket delivery.

Each gateway maintains its own local connection registry and subscription reference counts.

### 9.2 Frontend reconnection

When a WebSocket connection fails:

1. Detect the disconnection.
2. Reconnect using controlled retries.
3. Re-authenticate if required.
4. Resend market and interval subscriptions.
5. Receive a fresh candle snapshot.
6. Resume live updates.

Clients must not assume that updates published during disconnection will be replayed.

Snapshot delivery must use revision comparison and buffering to prevent older state from replacing newer live updates.

See `06-api-gateway-websocket-fanout.md`.

## 10. Duplicate, Stale and Invalid Events

Retries and recovery can introduce duplicate, delayed or invalid events.

**Duplicate trades:** Use stable trade identifiers and recoverable deduplication state to prevent repeated OHLCV updates.

**Out-of-order trades:** Use agreed execution-ordering rules and deterministic tie-breakers when timestamps are identical.

**Late trades:** Define an explicit policy for rejecting, correcting or reconciling trades received after candle finalization. Corrections must use newer revisions and propagate consistently.

**Stale updates:** Prevent older candle revisions from replacing newer Redis or gateway state.

**Invalid events:** Classify failures into transient errors and permanent data errors.

Transient failures should use controlled retries. Permanent errors may be routed to a dead-letter topic containing the original payload, source topic/partition/offset and failure reason.

The original offset must not be committed until the failure record is safely handled.

## 11. Graceful Shutdown and Health Checks

### 11.1 Graceful shutdown

The Market Ticker should:

- Stop accepting new processing work.
- Finish or safely abandon in-flight events.
- Avoid committing unsafe offsets.
- Preserve recoverable aggregation and finalized-candle work.
- Close connections cleanly.

The API Gateway should stop accepting connections, clean up subscriptions, release client resources and close active WebSockets.

### 11.2 Deployment recovery

Rolling deployments must account for Kafka rebalancing, in-flight events, duplicate processing and frontend reconnections.

Services should expose separate health checks:

- **Liveness:** Whether the process is running and able to make progress.
- **Readiness:** Whether the instance can safely accept its intended workload.

Temporary dependency failures should not automatically make every component unhealthy if it can safely continue its responsibilities.

## 12. Recovery Matrix

| Failure | Recovery mechanism |
|---|---|
| Ticker crash | Checkpoint restoration and Kafka replay |
| Kafka rebalance | Safe offset recovery |
| Duplicate trade | Event-ID deduplication |
| Redis outage | Reconnection and state reconstruction |
| Pub/Sub disconnect | Resubscription and fresh snapshots |
| TimescaleDB outage | Durable retries and idempotent writes |
| Finalized-candle publication failure | Durable handoff and reconciliation |
| Cold-storage sink outage | Kafka replay from recoverable position |
| MinIO outage | Retry pending archive operations |
| Gateway restart | Client reconnection and subscription restoration |
| Slow WebSocket client | Bounded queues and coalescing |
| Invalid trade event | Controlled dead-letter handling |

## 13. Monitoring and Alerting

Recovery metrics should cover:

| Area | Important metrics |
|---|---|
| Kafka and ticker | Consumer lag, processing failures, duplicates, rebalance count, checkpoint age |
| Redis | Connection status, write failures, publication failures, reconnect attempts |
| TimescaleDB | Write failures, retry count, persistence backlog, oldest pending candle |
| Cold storage | Consumer lag, upload failures, archive backlog, verification failures |
| API Gateway | Active connections, subscription count, snapshot latency, write failures |

Alerts should identify sustained consumer lag, repeated ticker restarts, growing persistence backlogs, Redis outages, failed archival and excessive WebSocket disconnections.

## 14. Recovery Testing

Recovery must be validated through deliberate failure testing.

**Ticker and Kafka**

- Stop the ticker during trade processing.
- Restart and verify replay from a safe offset.
- Confirm duplicate trades do not alter candle values twice.
- Verify active candle reconstruction.

**Redis and TimescaleDB**

- Interrupt Redis and verify latest-state reconstruction.
- Restore gateway subscriptions and fresh snapshots.
- Interrupt TimescaleDB and verify pending writes are retried without duplicates.

**Cold storage and gateway**

- Stop the sink and verify Kafka replay.
- Restart a gateway and verify client reconnection and subscription restoration.
- Simulate slow clients and verify bounded queue behaviour.

**End-to-end**

- Produce trades for multiple markets.
- Interrupt selected components.
- Restore dependencies and process pending work.
- Compare final OHLCV values against expected results.
- Verify historical persistence, archival and live delivery.

## 15. Recovery Objectives and Implementation Checklist

Define measurable operational targets before production:

| Objective | Description |
|---|---|
| RTO | Maximum acceptable recovery time |
| RPO | Maximum acceptable recoverable-state loss |
| Kafka retention | Available trade replay window |
| Checkpoint interval | Maximum interval between durable checkpoints |
| Persistence delay | Acceptable finalized-candle database delay |
| Archive delay | Acceptable MinIO archival delay |

Implementation checklist:

- [ ] Safe Kafka offset and checkpoint coordination.
- [ ] Stable event identifiers and deduplication.
- [ ] Durable active-candle recovery.
- [ ] Explicit late-trade and correction policy.
- [ ] Redis reconnection and state reconstruction.
- [ ] Durable TimescaleDB retry mechanism.
- [ ] Finalized-candle publication consistency strategy.
- [ ] Idempotent cold-storage processing and archive verification.
- [ ] Gateway and frontend reconnection.
- [ ] Liveness, readiness, metrics and alerts.
- [ ] Graceful shutdown and failure-injection testing.
- [ ] Defined and tested RTO/RPO targets.

## 16. Summary

The Market Ticker architecture must recover independently across processing, storage and delivery components.

The core principles are:

1. Kafka enables executed-trade replay.
2. Checkpoints and idempotent processing support candle reconstruction.
3. Offsets must not advance beyond recoverable processing effects.
4. Redis latest state can be reconstructed; Pub/Sub messages are not replayed.
5. TimescaleDB writes require durable retries and idempotency.
6. Finalized-candle publication and database persistence require explicit coordination.
7. Cold-storage processing must resume from recoverable positions.
8. Gateways and frontend clients recover through resubscription and fresh snapshots.
9. Failure recovery must be validated through end-to-end testing.

The architecture should prioritize recoverable processing and explicit consistency guarantees rather than assuming continuous availability of every component.
