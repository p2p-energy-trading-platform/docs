---
connie-title: Market Ticker Candle Aggregation
---

# Building energy candles

## Identity and time

A candle represents every accepted execution in **`[openTime, closeTime)`** for one interval. Its identity is `(interval, openTime)`. Use UTC `executed_at`, even during replay. The initial chart keeps `delivery_slot_start` out of the candle key.

For example, a trade at 10:16 for delivery at noon and another at 10:18 for delivery at 18:00 both contribute to the same 10:15–10:20 candle. A future slot filter would select fills by `delivery_slot_start` before applying these same execution-time windows. An aggregate candle alone cannot be split back into the two slots.

| Web control | Proposed API interval | Duration in seconds | UTC alignment |
|---|---|---:|---|
| `1m` | `1m` | 60 | Every minute |
| `5m` | `5m` | 300 | Minute 00, 05, 10, … |
| `15m` | `15m` | 900 | Minute 00, 15, 30, 45 |
| `1H` | `1h` | 3,600 | Start of hour |
| `4H` | `4h` | 14,400 | Hour 00, 04, 08, 12, 16, 20 |
| `1D` | `1d` | 86,400 | Midnight |

For duration `D` seconds, calculate `start = floor(executed_at.seconds / D) * D` and `end = start + D`. Preserve fractional seconds when comparing fills. A trade at exactly 10:20:00 enters the next five-minute window. A window with no fills produces no row. Show the gap instead of inventing a price or zero-volume trade.

The initial list follows `frontend-web/src/components/trade/types.ts`. The earlier `30m`, `1w` and `1M` options can be added with a history backfill and client support. A 30-minute chart still measures executions. For calendar extensions use Monday 00:00 UTC for weeks and the first of each month for months.

## One fill, six windows

The [sample trade](02-kafka-trade-consumption.md) at 10:15:10 updates windows starting at 10:15, 10:15, 10:15, 10:00, 08:00 and 00:00 respectively. Each receives 2,000 Wh. Summing volume across timeframes would count the same energy six times.

For each window, apply the following rules in the [storage transaction](05-timescaledb-historical-storage.md).

1. Compare fills by `(executed_at.seconds, executed_at.nanos, trade_id)` using UUID bytes for equal timestamps. This is a deterministic tie-breaker. The protobuf has no execution sequence, so actual matching order within a timestamp is unknown.
2. Initialize all four prices from the first fill. Store the smallest and largest ordering keys seen. A new minimum replaces open, a new maximum replaces close. Update high and low by price independently.
3. Add `quantity` to `volumeWh` and one to `tradeCount`. Use checked integer arithmetic. On overflow roll back the entire fill and alert. Never round a price or truncate Wh to whole kWh.
4. Start `revision` at 1. Increment once for each newly applied fill and once for the transition to closed. Duplicate deliveries, retries of a publication and cache rebuilds leave it unchanged.

## Worked example

These distinct fills execute on 20 December 2026. The price and fee columns are LKR minor units per kWh. T1–T3 abbreviate separate trade UUIDs.

| Fill | UTC execution | Price | Grid fee | Wh | Arrival |
|---|---|---:|---:|---:|---:|
| T1 | 10:15:10 | 4600 | 400 | 2000 | 2 |
| T2 | 10:16:20 | 4800 | 0 | 500 | 1 |
| T3 | 10:19:40 | 4500 | 100 | 1200 | 3 |

The active five-minute snapshot below uses the proposed gateway JSON shape. T1 determines open despite arriving after T2. T2 sets high. T3 sets both low and close.

```json
{
  "interval": "5m",
  "openTime": "2026-12-20T10:15:00Z",
  "closeTime": "2026-12-20T10:20:00Z",
  "open": 4600,
  "high": 4800,
  "low": 4500,
  "close": 4500,
  "volumeWh": 3700,
  "tradeCount": 3,
  "isClosed": false,
  "revision": 3
}
```

Display 46.00 / 48.00 / 45.00 / 45.00 LKR/kWh and 3.7 kWh. Keep integer units through the service, storage and API. Replaying T2 produces no revision.

## Closing and correcting a window

- **Open.** A new fill creates a row. Time advancing alone never creates one. Continue accepting fills during the configured grace period after `closeTime`.
- **Pending close.** A periodic worker selects due open windows even on an idle market. After grace, capture the read-committed end offsets for every input partition. Wait until the ticker group's committed next offsets reach that fixed snapshot. Follow `order-service/internal/worker/recovery_readiness.go` for stable-offset checks. An empty partition with no records to process is caught up. Unknown progress blocks closure.
- **Closed.** Lock each due row and recheck that it is still open. Set `isClosed=true`, increment the revision and record both live and archival work atomically. The example closes at revision 4. A later worker seeing it closed does nothing.
- **Late fill.** A stable Kafka offset cannot guarantee event-time completeness. Apply a valid unseen fill to a retained closed row using the same ordering rules. Keep it closed, increment once and publish a corrected full snapshot to both paths. If the window had no prior fills, create it and let the normal close worker process it. Hold events outside verified history for reconciliation.

For example, a fourth trade executed at 10:17 for 300 Wh at 4900 arriving after close raises high to 4900 and volume to 4000 Wh. Open and close stay unchanged, count becomes 4 and revision becomes 5. The 10:20 candle is unaffected. Other intervals containing 10:17 update independently, even if still open.
