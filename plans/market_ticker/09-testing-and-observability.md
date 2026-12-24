---
connie-title: Market Ticker Testing and Observability
---

# Testing and observability

These are acceptance tests for the proposed service. Run them in isolated infrastructure with test topics, credentials and consumer groups. A passing fixture test does not establish compatibility with the current engine checkout.

## Reproducible fixture

Save [the protobuf text record](02-kafka-trade-consumption.md) as `trade.textproto` in a temporary directory for T1. From that directory, set `PROTO_ROOT` to the absolute path to `gridx-workspace/protobuf/proto`. The example assumes the standard protobuf includes are under `/usr/include`.

```bash
protoc -I "$PROTO_ROOT" -I /usr/include --encode=gridx.trade.v1.TradeExecuted \
  gridx/trade/v1/trade_events.proto < trade.textproto > trade.bin
```

During this review, the serialized fixture passed the order and notification decoders in isolation. It does not reference actual orders, so a settlement integration test needs matching seeded orders and reservations.

In Go tests, use the generated `tradev1.TradeExecuted` and `proto.Marshal` as in `order-service/internal/worker/state_consumer_test.go`. Give T2, T3 and the correction distinct event and trade UUIDs. Use [the worked execution times and amounts](03-candle-aggregation.md). Control the clock, poll progress and finalizer so timing is repeatable.

| Operation | Expected five-minute row starting 10:15 UTC |
|---|---|
| Deliver T2, T1, T3 on different partitions | OHLC 4600 / 4800 / 4500 / 4500, 3700 Wh, count 3, open revision 3 |
| Resend T2 with another event UUID | Identical row. Still three processed trades. |
| Send a new execution exactly at 10:20 | Previous values unchanged. Separate 10:20 window. |
| Advance beyond grace with one partition behind | No premature close or archival send. |
| Catch up and run the finalizer twice | One closed revision 4 and one outbox entry for it. |
| Deliver the 10:17 correction | High 4900, volume 4000 Wh, count 4, closed revision 5. Both close versions recoverable. |

## Delivery slot compatibility

With the updated schema, encode T1 with and without the [additional fixture line](02-kafka-trade-consumption.md). Verify both versions decode in the existing consumers. Replay them in both orders through the ticker and expect one fill, one contribution per interval and the same known slot. A second distinct trade for another delivery slot in the same five minutes must update the same platform-wide candle.

For the initial release, verify that changing the order form's slot leaves the chart request and subscription unchanged. When option 2 is implemented, test that a selected slot excludes other slots and legacy fills with unknown delivery times. Switching back to all slots must restore the full series.

## Test matrix

| Layer | Cases that must pass |
|---|---|
| Domain | All six boundaries, UTC midnight, gaps, same timestamps with different UUIDs, sub-microsecond ordering, reverse delivery, checked overflow. Shuffle inputs and compare OHLCV to a sorted reference. |
| Decoder | Malformed bytes, empty or nil UUIDs, same user, repeated order, invalid Timestamp, 0 or 150 Wh, invalid price, negative fee, zero fee and different grids. Never add fees to OHLC. |
| Database | Apply Goose migrations as the ticker role on TimescaleDB. Race duplicate inserts, conflicting IDs and concurrent fills against close. Inject failure after the first window and verify rollback of every window and identity. Test range boundaries and paging without overlap. |
| Kafka | Separate groups each see a fill. Aborted transactions contribute nothing. Control markers advance offsets. Retry failed quarantine writes and offset commits. Rebalance mid-write and exercise an idle partition. |
| Redis | Rebuild from a cold start, trim both cache structures, publish a correction for an evicted window, retry a stale write, interrupt publication, then recover without another fill. |
| Gateway | Validate ticket use, allowed topics, invalid payloads, first and last subscriber hooks, Redis reconnect, two replicas, slow-client isolation, safe integer mapping and REST deadline errors. |
| Web | Replace generated data, convert seconds and units once, swap timeframes during a fetch, merge revision 5 ahead of REST revision 4, reconnect and show gaps honestly. |
| Archive | Fail between send and acknowledgement tracking, replay duplicate versions, upload corrections out of order and reconcile archived rows against TimescaleDB. |
| Disaster recovery | Restore a backup behind the group, test retention loss and prove a partial first window cannot appear as complete. |

## End-to-end check

1. Start an isolated Kafka, Redis and TimescaleDB with the GridX bootstrap. Migrate and start the ticker, gateway and web client. Authenticate using the existing ticket flow.
2. Subscribe two browsers to five minutes and one to fifteen minutes. Publish the fixture sequence. Compare REST, both timeframes, cached snapshots and visible chart values with the reference. Verify no user, grid, order or trade identifiers appear in client messages.
3. Restart ticker between database commit and offset acknowledgement. Interrupt Redis during close. Reconnect the browsers and verify exact recovery using the [failure matrix](08-recovery-and-failure-handling.md).
4. Enable the sink and compare the latest archived revision with the closed database row. Repeat with real matched test orders once the engine passes the [producer gate](02-kafka-trade-consumption.md). Check that order and notification continue to receive the same fill independently.

Use colocated Go unit tests and billing-style `test/integration` tests with disposable dependencies. Run formatting, `go vet ./...` and `go test -race ./...` in the future service CI. Include integration tests in a Docker-capable job. Exercise gateway and web changes in their own test suites.

## Signals and diagnosis

Reuse `slog` JSON logs and `gridx-infra/monitoring` Prometheus and Grafana. Add a ticker scrape target and dashboards. The names below are proposed except for the gateway metrics already declared in `api-gateway/src/observability/metrics.ts`.

| Signal | What to investigate |
|---|---|
| `ticker_trades_total{result}`, `ticker_offset_errors_total` and consumer lag by partition | Spike in invalid records after a producer change, stalled commits, uneven assignment or storage contention |
| `ticker_transaction_seconds` and `ticker_close_delay_seconds{interval}` | Time waiting for shared rows, a stuck partition or a delayed finalizer |
| `ticker_live_pending_oldest_seconds`, `ticker_outbox_oldest_seconds` and pending counts | Distinguish Redis delay from publication failure. Compare archive consumer lag separately. |
| `ticker_corrections_total{interval}` and `ticker_history_seconds` | Tune grace from observed lateness and profile range queries. |
| `gateway_ws_connections`, `gateway_ws_subscriptions`, `gateway_ws_closes_total{code}` | Fanout pressure or reconnect storms. Split slow clients from invalid frames in diagnostics. |

Log stage, source coordinates, result, interval and revision when applicable. Keep labels bounded. Never log tickets, credentials, party identifiers or raw payloads. Alert on new identity conflicts, stalled offsets with pending records, overdue closes, recovery windows at risk and sustained publication errors. An idle market alone is healthy.

Load-test bursts into the **same** current windows while clients reconnect and page history. Record trades per second, p50/p95/p99 commit and browser delivery latency, database lock wait, memory, lag and time to drain after a fault. Measure execution-to-arrival separately from processing latency so backfills do not distort live results. Use the results to set thresholds and recovery targets.
