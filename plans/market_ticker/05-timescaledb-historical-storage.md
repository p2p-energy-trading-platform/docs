---
connie-title: Market Ticker TimescaleDB Historical Storage
---

# TimescaleDB, history and publication

## Database boundary

`gridx-infra/init-scripts/timescaledb/00-config.sql` and `01-init-timescaledb.sql` bootstrap the extension, create the role from `MARKET_TICKER_SERVICE_USER` and give it ownership of `market_data` with search path `market_data, public`. Use that role against `TIMESCALE_DB`. Run ticker-owned Goose migrations there, following `iot-ingestion-dispatch/migrations`. Check an existing volume explicitly since bootstrap runs on database initialization.

## Proposed candle migration

Keep active and closed windows in the same hypertable. One query then returns a consistent chart, including a window that closes during the request. SQL names below map to the [public candle](03-candle-aggregation.md) with `timeframe` exposed as `interval`. Ordering keys remain internal.

```sql
CREATE TABLE market_data.candles (
    timeframe text NOT NULL CHECK (timeframe IN ('1m','5m','15m','1h','4h','1d')),
    open_time timestamptz NOT NULL,
    close_time timestamptz NOT NULL CHECK (close_time > open_time),
    open_price bigint NOT NULL,
    high_price bigint NOT NULL,
    low_price bigint NOT NULL CHECK (low_price > 0),
    close_price bigint NOT NULL,
    volume_wh bigint NOT NULL CHECK (volume_wh > 0),
    trade_count bigint NOT NULL CHECK (trade_count > 0),
    is_closed boolean NOT NULL DEFAULT false,
    revision bigint NOT NULL CHECK (revision > 0),
    first_seconds bigint NOT NULL,
    first_nanos integer NOT NULL CHECK (first_nanos BETWEEN 0 AND 999999999),
    first_trade_id uuid NOT NULL,
    last_seconds bigint NOT NULL,
    last_nanos integer NOT NULL CHECK (last_nanos BETWEEN 0 AND 999999999),
    last_trade_id uuid NOT NULL,
    PRIMARY KEY (timeframe, open_time),
    CHECK (open_price BETWEEN low_price AND high_price),
    CHECK (close_price BETWEEN low_price AND high_price)
);

SELECT create_hypertable('market_data.candles', 'open_time');

CREATE INDEX candles_due ON market_data.candles (close_time)
    WHERE NOT is_closed;
```

The primary key includes the partition time and supports range scans for one interval. Derive both bounds in the domain code. Keep separate seconds and nanos for the first and last trade. Converting those timestamps to PostgreSQL microseconds before comparison could reverse the open or close on replay.

## Supporting tables

Use ordinary PostgreSQL tables in the same schema and transaction. Global trade uniqueness must work across time windows.

| Proposed table | Key and minimum state |
|---|---|
| `processed_trades` | `trade_id` primary key. Keep normalized immutable fill fields excluding `event_id` for replay comparison, plus source coordinates. |
| `processed_events` | `event_id` primary key mapped to `trade_id`. Multiple event IDs can describe one trade. |
| `trade_quarantine` | Unique `(topic, partition_id, record_offset)`, reason, stage, source bytes, received time and resolution status. Restrict access and define expiry. |
| `live_pending` | Primary key `(timeframe, open_time)`, newest requested revision, pending time and retry state. |
| `candle_outbox` | Unique `(timeframe, open_time, revision)`, immutable closed snapshot, attempt count, next attempt and published timestamp. Index unsent work. |

Keep the proposed `delivery_slot_start` nullable on `processed_trades` only. The initial candle schema and indexes stay unchanged. If a replay adds a verified slot to an otherwise identical legacy fill, fill in the missing metadata without changing volume, count or revision. Preserve a known slot when replaying an older message. Quarantine conflicting known slots for the same trade ID.

## Write transaction

1. Claim trade and event identities with unique constraints. Compare conflicts against the stored values. A conflict requiring quarantine must leave no new accepted identity or partial candle changes. Roll back the attempted writes before recording the quarantine outcome.
2. Create missing windows with conflict-safe inserts. For existing rows, lock before reading and updating. Process `1m` through `1d` in increasing duration to keep lock ordering consistent across writers. Recheck `is_closed` under the lock.
3. Update ordering keys, OHLCV, count and revision according to [aggregation](03-candle-aggregation.md). Upsert pending live work for each changed window. For a correction to a closed row, insert its new outbox revision as well.
4. Commit all windows and identities together. Retry an aborted transaction as a unit. Redis calls and Kafka sends occur outside these locks.

The periodic close worker uses the same row locks. Only the worker that changes an open row to closed writes its close revision and pending work. A concurrent fill therefore either contributes to the close or creates a subsequent correction.

## History query

The proposed `ListCandles` request specifies an interval, optional inclusive `from`, exclusive `to` and page size. Filter by window start. Allow an omitted lower bound for initial chart load. For an omitted upper bound, use the end of the current window to include an execution exactly at its start. Reject invalid ranges. Fetch one extra row to decide whether an older page exists.

```sql
SELECT open_time, close_time, open_price, high_price, low_price, close_price,
       volume_wh, trade_count, is_closed, revision
FROM market_data.candles
WHERE timeframe = $1
  AND ($2::timestamptz IS NULL OR open_time >= $2)
  AND ($3::timestamptz IS NULL OR open_time < $3)
ORDER BY open_time DESC
LIMIT $4;
```

Bind `$4` to the validated limit plus one. Remove the extra row, reverse the page to ascending order and return `nextTo` equal to the oldest returned start only if more data exists. A client keeps the same lower bound and requests `to=nextTo`. An empty result is a successful empty list.

## Closed candles and cold storage

The relay reads immutable outbox snapshots and publishes to the proposed `market-candles` topic from the [pipeline diagram](../data_pipelines/diagram_overview.md). Use a stable UTF-8 key such as `5m/1797761700` for the interval and start second. Propose a binary `gridx.market.v1.Candle` value shared with the [query contract](06-api-gateway-websocket-fanout.md), including `is_closed=true`. Confirm the sink can decode it before provisioning.

Mark sent only after broker acknowledgement. A replay can duplicate a version or deliver a correction before an earlier close. The sink deduplicates by window and revision and selects the highest revision per window for history. A separate process owns batching, object uploads, manifests and verification in MinIO.

Do not expire history, drop deduplication state or compress still-mutable chunks until [recovery and retention](08-recovery-and-failure-handling.md) have been tested. Archived candles alone cannot reconstruct trade identities.
