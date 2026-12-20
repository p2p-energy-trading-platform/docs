---
connie-title: Market Ticker TimescaleDB Historical Storage
---


---

connie-title: Market Ticker - TimescaleDB Historical Storage
---

# TimescaleDB Historical Storage

## 1. Introduction

TimescaleDB is the persistent historical storage layer for the Market Ticker Service.

Redis maintains the latest candle state for real-time updates, while TimescaleDB stores finalized candles for historical queries.

The Market Ticker Service calculates and finalizes candles. TimescaleDB retains those records and supports historical retrieval.

## 2. Storage Responsibilities

| Component | Responsibility |
|---|---|
| Redis | Latest mutable candle state and real-time snapshots. |
| TimescaleDB | Finalized candle history and historical queries. |
| MinIO | Long-term cold storage for archived candle data. |

The ticker publishes finalized candle events to a dedicated Kafka topic for a separate archival pipeline. Batching and MinIO operations remain outside the real-time aggregation path.

## 3. Historical Persistence Lifecycle

When a candle reaches its finalization boundary, the ticker makes its finalized state available for persistence.

```mermaid
flowchart TD
    A[Kafka Executed Trades]
    B[Market Ticker]
    C[Candle Aggregation]
    D[Active Candle]
    E[Finalization]
    F[(Redis Latest State)]
    G[(TimescaleDB)]
    H[Kafka Finalized Candle Topic]
    I[Archival Consumer]
    J[(MinIO)]

    A --> B --> C --> D
    D -->|Live updates| F
    D --> E
    E --> G
    E --> F
    E --> H --> I --> J
```

The logical finalization flow is:

1. Complete the candle according to its ordering and late-trade policy.
2. Mark it as finalized.
3. Persist the finalized record in TimescaleDB.
4. Publish the finalized candle for downstream archival.

The implementation must coordinate database writes, Kafka publication and offset recovery to prevent permanent data loss.

## 4. Historical Candle Data Model

The proposed table is `market_candles`.

```sql
CREATE TABLE market_candles (
    market_id TEXT NOT NULL,
    interval TEXT NOT NULL,
    open_time TIMESTAMPTZ NOT NULL,
    close_time TIMESTAMPTZ NOT NULL,
    open NUMERIC NOT NULL,
    high NUMERIC NOT NULL,
    low NUMERIC NOT NULL,
    close NUMERIC NOT NULL,
    volume NUMERIC NOT NULL,
    trade_count BIGINT NOT NULL,
    revision BIGINT NOT NULL DEFAULT 1,
    is_closed BOOLEAN NOT NULL DEFAULT TRUE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    PRIMARY KEY (market_id, interval, open_time)
);
```

This is a proposed schema and must be aligned with existing GridX database conventions and the shared candle contract.

| Field | Purpose |
|---|---|
| `market_id`, `interval` | Identify the market and timeframe. |
| `open_time`, `close_time` | Define the candle's UTC time boundaries. |
| `open`, `high`, `low`, `close` | Store OHLC prices. |
| `volume`, `trade_count` | Store executed quantity and trade count. |
| `revision` | Identify the candle version. |
| `is_closed` | Indicate finalization status. |
| `created_at`, `updated_at` | Track record creation and modification. |

Prices and volumes should use numeric precision compatible with matching-engine trading rules.

### 4.1 Candle Identity and Boundaries

The logical candle identity is:

```text
market_id + interval + open_time
```

Candle windows use UTC and half-open intervals:

```text
[start_time, end_time)
```

For example, a 5-minute candle starting at 10:15 includes trades before 10:20, but a trade exactly at 10:20 belongs to the next candle.

The database and API must use one consistent `close_time` convention, preferably the exclusive end boundary.

## 5. Hypertable and Indexing Design

TimescaleDB hypertables partition time-series records into time-based chunks.

The proposed time dimension is `open_time`:

```sql
SELECT create_hypertable(
    'market_candles',
    'open_time',
    if_not_exists => TRUE
);
```

The exact function signature and configuration must be verified against the deployed TimescaleDB version.

The proposed lookup index is:

```sql
CREATE INDEX idx_market_candles_lookup
ON market_candles (
    market_id,
    interval,
    open_time DESC
);
```

This supports market/timeframe filtering and historical time-range queries.

The primary key includes the time partitioning column, helping enforce candle identity. Final uniqueness constraints must be validated against the deployed hypertable configuration.

## 6. Idempotent Historical Persistence

Kafka redelivery, service restarts and database retries can cause the same candle to be written more than once.

The persistence operation must therefore be idempotent, using:

```text
(market_id, interval, open_time)
```

as the logical conflict key.

An illustrative upsert is:

```sql
INSERT INTO market_candles (
    market_id, interval, open_time, close_time,
    open, high, low, close, volume,
    trade_count, revision, is_closed
)
VALUES ($1, $2, $3, $4, $5, $6, $7,
        $8, $9, $10, $11, $12)
ON CONFLICT (market_id, interval, open_time)
DO UPDATE SET
    close_time = EXCLUDED.close_time,
    open = EXCLUDED.open,
    high = EXCLUDED.high,
    low = EXCLUDED.low,
    close = EXCLUDED.close,
    volume = EXCLUDED.volume,
    trade_count = EXCLUDED.trade_count,
    revision = EXCLUDED.revision,
    is_closed = EXCLUDED.is_closed,
    updated_at = NOW()
WHERE market_candles.revision < EXCLUDED.revision;
```

Revision comparison prevents older states from overwriting newer records. Finalized candle corrections must follow the agreed late-trade policy and use a higher revision.

The SQL is illustrative and must be validated against the actual schema and TimescaleDB constraints.

## 7. Write Strategy and Recovery

Historical persistence should not block real-time aggregation or WebSocket distribution.

The implementation should consider:

- Asynchronous writes and bounded queues.
- Connection pooling and batching.
- Retry with bounded backoff.
- Idempotent upserts.
- Persistence latency and failure monitoring.

If a database write fails, the ticker must retain enough recoverable state to retry it. Kafka offsets must not advance in a way that permanently skips unpersisted data.

Possible recovery mechanisms include replaying uncommitted Kafka events, persisting recoverable candle state, and using idempotent database writes. A transactional outbox or equivalent mechanism may be needed when coordinating database persistence with Kafka publication.

A Redis update alone does not prove that historical persistence succeeded. Database writes and Kafka publication must not be assumed to form one atomic operation.

## 8. Historical Query Interface

A proposed endpoint is:

```http
GET /api/market/candles
```

Example parameters:

```text
market_id=BTC-USD
interval=5m
start_time=2026-12-20T10:00:00Z
end_time=2026-12-20T12:00:00Z
limit=500
```

The API should validate the market, timeframe, time range and result limit, then return candles in chronological order.

Example query:

```sql
SELECT *
FROM market_candles
WHERE market_id = $1
  AND interval = $2
  AND open_time >= $3
  AND open_time < $4
ORDER BY open_time ASC
LIMIT $5;
```

The actual route and response format must follow existing API Gateway conventions.

## 9. Historical and Real-Time Integration

Historical and live candles are delivered through separate paths:

```text
Historical:
Frontend -> REST API -> TimescaleDB

Real-time:
Market Ticker -> Redis Pub/Sub -> API Gateway -> WebSocket
```

The frontend combines both using candle identity:

```text
market_id + interval + open_time
```

A live update for an existing historical candle should update that candle rather than create a duplicate. Revision comparison prevents stale updates from replacing newer state.

The API Gateway must also apply the snapshot/live-update synchronization described in the Redis document.

## 10. Retention and Cold Storage

TimescaleDB retains historical data required for normal application queries. Older records may eventually be archived in MinIO.

The proposed archival flow is:

```text
Market Ticker
    -> Kafka finalized-candle topic
    -> Separate archival consumer or sink
    -> Batch and serialize records
    -> MinIO
```

Before deleting older TimescaleDB records, verify that archival completed successfully, the archived data is readable, and the retention requirements are satisfied.

Retention periods, chunk policies and archival schedules must be determined from actual storage and business requirements.

## 11. Security and Observability

Use a dedicated database role with only the permissions required by the application.

- Keep credentials in environment-based configuration.
- Restrict database network access.
- Use TLS where required.
- Apply query limits and avoid direct frontend database access.

Monitor:

| Metric | Purpose |
|---|---|
| Database connections | Availability and pool usage. |
| Insert/upsert rate | Persistence throughput. |
| Write latency and failures | Persistence health. |
| Retry count | Repeated database failures. |
| Historical query latency | Retrieval performance. |
| Storage and chunk growth | Capacity planning. |
| Archive success/failure | Cold-storage reliability. |

Logs should include market, timeframe, candle identity and operation context without exposing credentials.

## 12. Testing Strategy

Validate the implementation with:

- **Schema:** Table creation, hypertable conversion, constraints, indexes and version compatibility.
- **Persistence:** Inserts, duplicate writes, higher revisions, stale revisions and finalized corrections.
- **Queries:** Market/timeframe filtering, UTC boundaries, ordering, limits and representative query performance.
- **Recovery:** Database outages, retries, Kafka redelivery, service restarts and offset handling.
- **Integration:** Historical API retrieval, frontend historical/live merging and independent MinIO archival.

## 13. Implementation Contract Checklist

- [ ] Final candle schema, numeric precision and timestamp conventions.
- [ ] Candle identity, revision and finalization rules.
- [ ] Late-trade correction policy.
- [ ] TimescaleDB version, hypertable and index configuration.
- [ ] Idempotent write and retry strategy.
- [ ] Kafka offset and persistence coordination.
- [ ] Historical API route and response contract.
- [ ] Retention and MinIO archival policy.
- [ ] Database access controls and monitoring.

## 14. Summary

TimescaleDB stores finalized candle history and supports historical market-data queries.

Redis provides the latest mutable candle state, TimescaleDB retains finalized records, Kafka supports durable event processing and archival, and MinIO provides long-term cold storage.

The Market Ticker remains responsible for aggregation and finalization. Idempotent persistence, revision handling, recovery coordination and explicit retention policies maintain historical data consistency.
