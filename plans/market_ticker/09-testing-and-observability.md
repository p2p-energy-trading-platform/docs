---
connie-title: Market Ticker Testing and Observability
---


# Testing and Observability

## 1. Introduction

The Market Ticker processes executed trades, aggregates candles, stores market state, persists historical data and distributes real-time updates.

Testing must validate the complete pipeline rather than candle aggregation alone.

This document defines the testing and observability requirements needed to verify correctness, performance, reliability and recovery.

## 2. Testing Objectives

Testing must verify:

- **Candle correctness:** Accurate OHLCV values, trade counts, boundaries and revisions.
- **Data consistency:** Consistent candle state across Redis, TimescaleDB, Kafka and MinIO.
- **Real-time delivery:** Correct WebSocket updates for subscribed clients.
- **Failure recovery:** Safe recovery from component interruptions and restarts.
- **Performance:** Stable processing under expected and peak workloads.
- **Scalability:** Bounded resource usage as markets and connected clients increase.

## 3. Testing Architecture

Testing should follow the production component boundaries.

```mermaid
flowchart TD
    A[Executed Trade Events] --> B[Kafka]
    B --> C[Market Ticker]
    C --> D[Aggregation Tests]
    C --> E[Redis Tests]
    C --> F[TimescaleDB Tests]
    C --> G[Finalized Candle Kafka]
    E --> H[API Gateway]
    H --> I[WebSocket Tests]
    G --> J[Cold Storage Sink]
    J --> K[MinIO Tests]
    D --> L[End-to-End Validation]
    I --> L
    F --> L
    K --> L
```

Use isolated unit and component tests alongside integration and end-to-end tests.

## 4. Unit Testing

Unit tests should validate individual processing rules without requiring the complete infrastructure.

### 4.1 Trade validation and deduplication

Test:

- Valid and malformed trade events.
- Missing identifiers and timestamps.
- Invalid prices and quantities.
- Unsupported event versions.
- Duplicate event delivery.
- Distinct trades with identical timestamps.
- Deduplication across service restarts.

### 4.2 Candle aggregation

Verify OHLCV calculations using deterministic input data.

Example:

| Trade | Price | Quantity |
|---|---:|---:|
| T1 | 100 | 5 |
| T2 | 105 | 3 |
| T3 | 98 | 4 |
| T4 | 103 | 2 |

Expected: Open 100, High 105, Low 98, Close 103, Volume 14, Trade count 4.

Also test single-trade candles, repeated prices, out-of-order events, late trades, finalization and corrections.

### 4.3 Boundaries and revisions

Test UTC candle boundaries using half-open windows `[open_time, end_time)`.

Cover fixed-duration and calendar intervals, including day, week, month and leap-year transitions.

Verify that older revisions cannot overwrite newer state and that accepted corrections propagate consistently.

## 5. Component and Integration Testing

| Component | Important validation |
|---|---|
| Kafka | Topic configuration, event decoding, partition ordering, offsets, rebalancing and invalid-event handling |
| Redis | Latest-state writes, Pub/Sub delivery, key/channel naming, stale revisions and reconnection |
| TimescaleDB | Inserts, idempotent upserts, revision handling, historical queries and retry behaviour |
| API Gateway | Authentication, subscriptions, unsubscriptions, reference counting and snapshot synchronization |
| Cold-storage sink | Kafka consumption, MinIO uploads, retries, replay and archive verification |

Integration tests should use representative event schemas and infrastructure versions compatible with the intended deployment.

## 6. End-to-End Testing

### 6.1 Trade-to-client flow

Verify the complete workflow:

1. Produce an executed trade.
2. Publish it to Kafka.
3. Confirm ticker consumption and candle aggregation.
4. Verify the latest candle in Redis.
5. Verify Redis Pub/Sub publication.
6. Confirm API Gateway receipt and WebSocket delivery.
7. Finalize the candle.
8. Verify TimescaleDB persistence.
9. Verify finalized-candle Kafka publication.
10. Confirm MinIO archival.

### 6.2 Historical and live data

Verify that the frontend can retrieve historical candles through REST and receive the latest snapshot and subsequent updates through WebSocket.

### 6.3 Multi-market and multi-interval

Test concurrent markets and intervals. Confirm that trades update the correct candles and that Redis keys, channels and WebSocket subscriptions do not leak data between markets.

## 7. Failure and Recovery Testing

Validate the recovery scenarios defined in `08-recovery-and-failure-handling.md`.

| Scenario | Expected result |
|---|---|
| Ticker crash | Resume from a safe checkpoint or Kafka position |
| Duplicate trades | No double-counting |
| Redis outage | Reconstruct latest state and restore subscriptions |
| TimescaleDB outage | Retry pending writes idempotently |
| Gateway restart | Clients reconnect and retrieve snapshots |
| Sink interruption | Resume archival from a recoverable position |
| Slow client | Bounded queue without affecting other clients |

Verify recovered data, not just whether services successfully restart.

## 8. Performance and Load Testing

Performance tests should establish sustainable operating limits.

| Area | Measurements |
|---|---|
| Trade ingestion | Events/sec, consumer lag, processing latency |
| Aggregation | Candle update duration, active state count, memory usage |
| Redis | Write latency, publication rate, reconnect time |
| TimescaleDB | Insert throughput, query latency, connection usage |
| WebSocket | Concurrent connections, delivery latency, queue depth |
| Cold storage | Sink throughput, upload latency, archive backlog |

Test baseline, peak, burst and sustained workloads. Include degraded dependency scenarios and deliberately slow WebSocket clients.

## 9. Latency Measurement

Measure latency across the complete pipeline:

```mermaid
flowchart LR
    A[Trade Executed] --> B[Kafka]
    B --> C[Ticker]
    C --> D[Aggregation]
    D --> E[Redis]
    E --> F[Gateway]
    F --> G[WebSocket]
    G --> H[Frontend]
```

Track trade publication, consumer, aggregation, Redis, gateway and WebSocket delivery durations.

Distinguish execution timestamps from processing timestamps. Use synchronized clocks for cross-service measurements and monotonic clocks for local duration measurements where appropriate.

Measure p50, p90, p95 and p99 rather than relying only on average latency.

## 10. Observability

Observability should cover three areas:

**Metrics:** Numerical information about throughput, latency, errors and resource usage.

**Logs:** Structured records containing service, environment, timestamp, log level, market, interval, Kafka topic/partition/offset and error details where relevant.

**Tracing:** Trace context across event production, Kafka consumption, aggregation, Redis, gateway processing and delivery where supported.

Avoid logging credentials, tokens or unnecessary sensitive payloads. Use sampling where high-volume tracing would create excessive overhead.

## 11. Prometheus Metrics

Prometheus should collect application and infrastructure metrics. The following application metric names are illustrative.

| Area | Example metrics |
|---|---|
| Trade processing | `trades_consumed_total`, `trades_processed_total`, `duplicate_trades_total`, `trade_processing_duration_seconds` |
| Aggregation | `candles_created_total`, `candles_finalized_total`, `active_candles`, `candle_aggregation_duration_seconds` |
| Redis | `redis_write_failures_total`, `redis_publish_failures_total`, `redis_operation_duration_seconds` |
| Persistence | `candle_persistence_failures_total`, `pending_candles`, `candle_persistence_duration_seconds` |
| Gateway | `websocket_connections`, `websocket_messages_sent_total`, `redis_subscriptions`, `client_queue_depth` |
| Cold storage | Consumer lag, upload failures and archive backlog |

Use consistent units and bounded labels such as service, environment, operation and interval. Avoid unbounded labels such as trade IDs, user IDs and connection IDs.

## 12. Grafana Dashboards and Alerting

Grafana should provide focused dashboards for operational investigation.

| Dashboard | Suggested panels |
|---|---|
| Market Ticker Overview | Trade rate, consumer lag, aggregation latency, active candles, errors |
| Redis and Storage | Redis health, write latency, persistence failures, pending backlog |
| API Gateway | WebSocket connections, message rate, queue depth, write failures |
| Cold Storage | Consumer lag, upload failures, archive latency and backlog |

Configure warning and critical alerts for:

- Sustained Kafka consumer lag.
- Ticker processing interruptions or repeated restarts.
- Redis connectivity failures.
- Growing TimescaleDB persistence backlog.
- Finalized-candle publication failures.
- Cold-storage delays.
- Excessive WebSocket failures.
- Invalid or outdated recovery checkpoints.

Thresholds should be based on measured workloads. Each alert should identify severity, affected service and investigation steps.

## 13. Test Data and CI

Use deterministic trade datasets containing multiple markets, intervals, prices, quantities, boundary timestamps, duplicates, delayed events and invalid payloads.

Keep development, CI, integration, performance and production configurations separate. Use isolated topics, consumer groups and database state for tests.

Pull request checks should include:

- Unit tests and build validation.
- Formatting, linting and static analysis.
- Relevant integration tests.
- Dependency vulnerability checks.

Run larger performance and failure-recovery tests separately where appropriate. Compare throughput, latency and resource usage after significant changes.

## 14. Operational Investigation

When an alert occurs, investigate the pipeline in order:

1. Check ticker health and Kafka consumer lag.
2. Inspect trade validation and aggregation errors.
3. Check Redis connectivity and latency.
4. Inspect TimescaleDB failures and pending writes.
5. Check finalized-candle publication and sink lag.
6. Inspect gateway subscriptions and WebSocket delivery.
7. Compare latency across affected stages.
8. Verify recovery and confirm that backlogs have cleared.

## 15. Implementation Checklist

- [ ] Test trade validation, deduplication and OHLCV calculations.
- [ ] Test UTC boundaries, ordering and candle revisions.
- [ ] Validate Kafka, Redis and TimescaleDB integrations.
- [ ] Test gateway subscriptions and WebSocket delivery.
- [ ] Validate finalized-candle publication and MinIO archival.
- [ ] Run end-to-end and multi-market tests.
- [ ] Perform failure-recovery and slow-client tests.
- [ ] Measure throughput and latency under load.
- [ ] Expose application metrics for Prometheus.
- [ ] Create Grafana operational dashboards.
- [ ] Implement structured logging and tracing where appropriate.
- [ ] Configure warning and critical alerts.
- [ ] Automate relevant checks through CI.
- [ ] Document operational investigation procedures.

## 16. Summary

Testing and observability must validate the Market Ticker as a complete distributed system.

The implementation must demonstrate correct candle calculations, reliable component integration, recoverable processing, consistent historical persistence and real-time delivery.

Prometheus, Grafana, structured logs and distributed tracing should make failures and bottlenecks visible.

The system should be validated under normal workloads, peak traffic and component failures before production deployment.
