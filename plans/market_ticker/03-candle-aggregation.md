---
connie-title: Market Ticker Candle Aggregation
---


---
connie-title: Market Ticker - Candle Aggregation
---

# Market Ticker - Candle Aggregation

## 1. Introduction

The Candle Aggregation Engine converts executed trade events from Kafka into time-based OHLCV (Open, High, Low, Close, Volume) candles.

The Market Ticker Service aggregates trades for each supported market and timeframe. Active candles are updated as new trades arrive. Once a candle satisfies its finalization conditions, it is marked as closed and made available for historical persistence.

This document explains the candle data model, timeframe boundaries, OHLCV calculations, trade ordering and candle finalization.

## 2. Candle Data Model

Each candle contains the following information:

| Field | Description |
|---|---|
| `symbol` | Market identifier. |
| `interval` | Candle timeframe. |
| `open_time` | Start of the candle window. |
| `close_time` | Exclusive end of the candle window. |
| `open` | First qualifying trade price. |
| `high` | Highest trade price. |
| `low` | Lowest trade price. |
| `close` | Last qualifying trade price. |
| `volume` | Total executed energy quantity. |
| `trade_count` | Number of unique executed trades. |
| `is_closed` | Indicates whether the candle is finalized. |
| `revision` | Version of the candle state, if implemented. |

Example:

```json
{
  "symbol": "GRID_A_GRID_B",
  "interval": "5m",
  "open_time": "2026-12-20T10:15:00Z",
  "close_time": "2026-12-20T10:20:00Z",
  "open": "25.50",
  "high": "27.00",
  "low": "24.75",
  "close": "26.25",
  "volume": "45.75",
  "trade_count": 8,
  "is_closed": false,
  "revision": 12
}
```

This is illustrative. Final field names, types, timestamp precision and numeric precision must follow the shared GridX market-data contract.

## 3. Supported Timeframes

The initial proposed timeframe set is:

| Interval | Duration / Calendar Window |
|---|---|
| `5m` | 5 minutes |
| `15m` | 15 minutes |
| `30m` | 30 minutes |
| `1h` | 1 hour |
| `4h` | 4 hours |
| `1d` | 1 calendar day |
| `1w` | 1 calendar week |
| `1M` | 1 calendar month |

These intervals must be aligned with frontend chart requirements and existing GridX contracts.

Timeframe definitions should be configurable rather than implemented through duplicated timeframe-specific logic.

## 4. Candle Window Calculation

All candle boundaries use UTC to ensure consistent aggregation across service instances.

### 4.1 Fixed-Duration Timeframes

For a fixed-duration interval \(D\) and execution timestamp \(T\):

\[
open\_time = \left\lfloor \frac{T}{D} \right\rfloor \times D
\]

Candle windows use half-open intervals:

\[
[open\_time,\ open\_time+D)
\]

For example, a five-minute candle beginning at 10:15 UTC includes trades from 10:15:00 up to, but not including, 10:20:00.

A trade executed exactly at 10:20:00 belongs to the next candle.

### 4.2 Calendar-Based Timeframes

Daily, weekly and monthly candles require calendar-aware boundaries.

| Interval | Proposed UTC Boundary |
|---|---|
| `1d` | Midnight |
| `1w` | Monday 00:00 |
| `1M` | First day of the month at 00:00 |

Monthly windows must account for different month lengths. Internal calculations use exclusive end boundaries; any inclusive display convention belongs to the API layer.

## 5. OHLCV Calculation Rules

Only successfully executed trades contribute to candle calculations. Unmatched orders, cancelled orders and order-book updates are excluded.

For qualifying trades \(P_1, P_2, \ldots, P_n\):

- **Open:** Price of the first trade under the agreed ordering policy.
- **High:** Maximum executed trade price.
- **Low:** Minimum executed trade price.
- **Close:** Price of the last trade under the agreed ordering policy.
- **Volume:** Sum of executed energy quantities.
- **Trade count:** Number of unique executed trades.

\[
High = \max(P_1,P_2,\ldots,P_n)
\]

\[
Low = \min(P_1,P_2,\ldots,P_n)
\]

\[
Volume = \sum_{i=1}^{n} Quantity_i
\]

The close represents the last executed trade price, not an energy settlement price or market average.

### Example

Assume these trades belong to the same five-minute candle:

| Trade | Execution Time | Price | Quantity |
|---|---|---:|---:|
| T1 | 10:15:10 | 25.50 | 10 |
| T2 | 10:15:45 | 26.00 | 5 |
| T3 | 10:16:20 | 24.75 | 12 |
| T4 | 10:18:05 | 27.00 | 8 |
| T5 | 10:19:40 | 26.25 | 10 |

The resulting candle is:

| Field | Value |
|---|---:|
| Open | 25.50 |
| High | 27.00 |
| Low | 24.75 |
| Close | 26.25 |
| Volume | 45 |
| Trade count | 5 |

A duplicate trade must not increase volume or trade count.

## 6. Multiple Timeframe Aggregation

A single executed trade contributes to the corresponding candle window for every supported timeframe.

For example, a trade executed at 10:17 UTC may update the five-minute, fifteen-minute, thirty-minute, hourly, four-hour, daily, weekly and monthly candles.

Each timeframe's window is calculated independently.

```mermaid
flowchart TD
    A["Executed Trade Event"]
    B["Validate Trade"]
    C["Identify Market and Execution Time"]
    D["Resolve Supported Timeframes"]
    E["Calculate Candle Windows"]
    F["Update OHLCV States"]
    G["Publish Changed Candle States"]

    A --> B --> C --> D --> E --> F --> G
```

The implementation may optimize processing, but it must preserve the same aggregation rules for every timeframe.

## 7. Trade Ordering and Late Events

OHLCV calculations must use execution order rather than simply relying on event arrival order.

The proposed ordering contract is:

1. Execution timestamp.
2. Stable execution sequence or event identifier when timestamps are identical.

The Matching Engine must provide or agree on the tie-breaking mechanism. Kafka partition ordering can support per-market ordering, but delayed events and replay must still be handled.

A late-arriving trade is a valid executed-trade event received after the normal processing period for its candle window.

- If its candle is still active, include it using the normal aggregation rules.
- If it arrives after finalization, apply the agreed correction, reconciliation or rejection policy.
- Never silently discard late events.

A configurable grace period may delay finalization to allow outstanding events to arrive. Its duration must be based on observed processing latency and recovery requirements.

The exact late-event policy remains an implementation decision.

## 8. Candle Lifecycle and Revisions

A candle follows this lifecycle:

1. **Active:** Created when the first qualifying trade arrives and updated as additional trades are processed.
2. **Finalization pending:** Its time window has ended, but the service is still checking processing progress and lateness conditions.
3. **Finalized:** Its OHLCV values are considered complete under the accepted policy.

The latest active candle state is maintained in Redis. Finalized candles are persisted in TimescaleDB and published to the finalized-candle Kafka topic.

A candle is identified by its market, timeframe and start timestamp. Its revision distinguishes successive versions of the same candle.

Revisions should increase when a new externally visible state is published. Consumers must not allow an older revision to overwrite a newer one.

Post-finalization corrections, if supported, must follow an explicit revision and historical-update mechanism.

## 9. Empty Candles and Numeric Accuracy

The initial design does not automatically create candles for intervals without executed trades.

If continuous chart intervals are required, empty candles may be generated using an agreed carry-forward policy. They must be distinguishable from candles containing actual trades.

Price and quantity calculations must preserve the precision defined by the market-data contract. Fixed-point integers or decimal arithmetic should be used where binary floating-point errors would be unacceptable.

The implementation must also detect invalid values and numeric overflow rather than silently rounding or truncating them.

## 10. Aggregation State and Recovery

Active candle state must survive or be reconstructable after a service restart.

Recovery must account for candle values, processed trade identities, ordering information, revisions and Kafka consumer offsets.

Redis provides the latest active candle snapshot but must not be treated as the only durable recovery mechanism. Kafka replay, deduplication and persisted state must be coordinated to prevent lost or double-counted trades.

Detailed recovery behaviour is covered in [08 - Recovery and Failure Handling](08-recovery-and-failure-handling.md).

## 11. Summary

The Candle Aggregation Engine transforms executed trades into OHLCV candle states for multiple markets and timeframes.

Its correctness depends on consistent UTC boundaries, accurate OHLCV calculations, deterministic trade ordering, duplicate prevention and controlled finalization.

These candle states feed Redis for live updates and TimescaleDB for historical market data.
```
