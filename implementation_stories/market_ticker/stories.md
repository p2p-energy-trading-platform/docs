---
connie-title: Market Ticker - Implementation Stories
---

# Market ticker implementation stories

The [market ticker plan](../../plans/market_ticker/README.md) covers the full path from a matched trade to the web chart and archive. **Release 1 ships the platform-wide chart across all delivery slots.** Preserve the delivery slot on each new fill now. The selector and filtered candles belong to the later backlog.

## Delivery order

| Story | Deliverable | Lead | Depends on |
|---|---|---|---|
| Task 1 | Compatible trade producer and shared candle contracts | Protobuf and matching engine | Can start immediately |
| Task 2 | Runnable Go service and database migrations | Ticker and infrastructure | Can start immediately |
| Task 3 | Durable platform-wide candles from Kafka | Ticker | Task 2 and the Go SDK from Task 1 |
| Task 4 | Closed candles, corrections and queryable history | Ticker | Task 3 |
| Task 5 | Authenticated chart history and live updates | Gateway and ticker | Task 4 |
| Task 6 | Live chart in the web trading terminal | Web | Task 5 |
| Task 7 | Verified archive of closed candles in MinIO | Ticker and infrastructure | Task 4 |
| Task 8 | End-to-end recovery, monitoring and rollout | Ticker and infrastructure | Task 1 through Task 7 |

Task 1 and Task 2 can run in parallel. Publish the SDKs early in Task 1 so Task 3 can use [serialized test fills](../../plans/market_ticker/09-testing-and-observability.md) while the engine is being updated. After Task 4, the archive can proceed independently of the gateway and web work. The first live chart demo is Task 6. Release verification in Task 8 requires real matched orders.

## Task 1 — Publish the trade and candle contracts and emit compatible fills

**Repositories** — `protobuf`, `cpp-sdk`, `go-sdk`, `typescript-sdk`, `matching-engine`

**Outcome** — Order, notification and ticker can consume the same execution. Ticker and gateway share one candle definition.

**Acceptance criteria**

- [ ] Append only `google.protobuf.Timestamp delivery_slot_start = 21;` to `gridx.trade.v1.TradeExecuted`. Preserve the existing tags, reserved fields and topic. Verify older decoders accept fixtures with and without field 21.
- [ ] Define `gridx.market.v1.Candle` and `MarketService.ListCandles` using the agreed integer units, UTC bounds, revision, closed flag and paging fields. Release the generated SDKs and record the versions. Round-trip a candle between Go and TypeScript.
- [ ] Update the engine's C++ SDK, mapper and Compose settings. Consume `order.accepted` and emit binary fills on `trade.executed` keyed by stable trade UUID. Supply a nonempty event UUID, current order, user and grid IDs, execution time, Wh, energy price and separate grid fee.
- [ ] Match two test orders. Verify the emitted slot equals their common delivery start even when the execution occurs hours earlier. Verify a retry preserves trade identity and slot. Capture a test record and confirm order and notification can decode it.

**Plan** — [Kafka contract and producer gaps](../../plans/market_ticker/02-kafka-trade-consumption.md) · [Candle and query fields](../../plans/market_ticker/06-api-gateway-websocket-fanout.md)

## Task 2 — Run the Go ticker against shared GridX infrastructure

**Repositories** — `market-ticker-service` (new), `gridx-workspace`, `gridx-infra`

**Outcome** — A developer can start the ticker from a clean workspace and migrate an existing TimescaleDB volume without resetting it.

**Acceptance criteria**

- [x] Follow the order and billing Go layout with `cmd/ticker`, `cmd/migrate`, application wiring, validated environment configuration, structured logging, graceful shutdown and colocated tests. Include the Dockerfile, Compose service, Taskfile, example environment and CI checks.
- [x] Register the repository in the workspace Taskfile and root Compose. Reach Kafka, Redis and TimescaleDB through the shared network. Provision input and output topic access and an independent ticker consumer group.
- [x] Run embedded Goose migrations as the ticker role in `market_data`. Create the candle hypertable, trade and event tracking, quarantine, pending live updates and closed-candle outbox. Keep the nullable delivery slot on processed trades only. Verify access to private tables is restricted.
- [x] Demonstrate migration status and upgrade on clean and existing volumes. Invalid settings fail startup. Expose `/healthz`, gRPC health and `/metrics`. A missing migration prevents readiness.

**Plan** — [Go layout](../../plans/market_ticker/11-service-folder-structure.md) · [Storage schema](../../plans/market_ticker/05-timescaledb-historical-storage.md) · [Configuration and provisioning](../../plans/market_ticker/10-production-readiness.md)

## Task 3 — Turn Kafka fills into replay-safe energy candles

**Repository** — `market-ticker-service`

**Outcome** — Every valid execution contributes exactly once to all six chart intervals, including after redelivery or a consumer restart.

**Acceptance criteria**

- [x] Consume committed `trade.executed` records with manual offset management. Validate UUIDs, distinct parties and orders, timestamp, positive price, nonnegative fee and positive quantities in 100 Wh steps. Skip transaction markers safely. Quarantine invalid records durably before advancing.
- [x] Use UTC execution time and half-open windows for `1m`, `5m`, `15m`, `1h`, `4h` and `1d`. Combine all grids and slots. Order fills by timestamp including nanos, then trade UUID. Use checked integer arithmetic, exclude fees and leave empty windows absent.
- [x] Commit trade and event identities, ordering keys, all window updates and pending live work in one transaction. Commit the Kafka offset afterwards. Retry a failed write or acknowledgement without skipping a record.
- [x] Replay identical fills with different event IDs and with or without slot metadata. Preserve a known slot without changing OHLCV or revision. Flag malformed slot metadata, keep otherwise valid fills in the aggregate and quarantine conflicting known identities or slots.
- [x] Deliver the worked example out of order across partitions. The 10:15 five-minute candle has OHLC 4600 / 4800 / 4500 / 4500, 3700 Wh, three fills and revision 3. Inject a mid-transaction failure and a restart after commit. The recovered result is identical.

**Plan** — [Trade consumption](../../plans/market_ticker/02-kafka-trade-consumption.md) · [Worked example](../../plans/market_ticker/03-candle-aggregation.md) · [Write transaction](../../plans/market_ticker/05-timescaledb-historical-storage.md)

## Task 4 — Close candles, apply late fills and serve chart history

**Repository** — `market-ticker-service`

**Outcome** — A chart query returns open and closed windows in time order, including corrections after the market goes quiet.

**Acceptance criteria**

- [x] Gate initial readiness on catch-up. After the grace period, capture stable end offsets across all input partitions and wait for committed progress. Close due windows even without a new fill. A lagging partition delays closure.
- [x] Lock and recheck the candle before closing. Persist its new revision, pending live work and immutable archive outbox row atomically. Running the finalizer twice produces one close.
- [x] Apply valid late fills to retained windows. Keep closed windows closed and publish a higher revision through both pending paths. Route fills outside verified history to reconciliation. The example closes at revision 4 and the late fill produces revision 5, high 4900 and 4000 Wh.
- [x] Implement `ListCandles` with interval validation, inclusive `from`, exclusive `to`, default 72 rows and a maximum of 500. Return the newest page in ascending order with `nextTo` only when more rows exist. Test gaps, empty history, invalid requests and adjacent pages without duplicates.

**Plan** — [Closing and correcting](../../plans/market_ticker/03-candle-aggregation.md) · [History and outbox](../../plans/market_ticker/05-timescaledb-historical-storage.md) · [Catch-up and recovery](../../plans/market_ticker/08-recovery-and-failure-handling.md)

## Task 5 — Deliver candle history and live updates through the gateway

**Repositories** — `market-ticker-service`, `api-gateway`

**Outcome** — A signed-in client can load history and follow revisions using the existing GridX WebSocket. Coordinate with [gateway story US-7.6](../api_gateway/stories.md) so the gateway work is tracked once.

**Acceptance criteria**

- [x] Bootstrap bounded recent Redis snapshots from TimescaleDB. Drain pending changes, update cache before publishing and prevent stale revisions from overwriting newer data. Publish corrections even for evicted windows. Clear only the pending revision actually sent.
- [x] Wire the typed ticker client and authenticated, rate-limited `GET /api/v1/market/candles`. Validate range and safe integer conversion. Return distinct responses for empty history, bad requests and unavailable upstreams.
- [x] Register a topic provider for `market.candles.<interval>` on the existing ticketed socket. Allow only supported intervals. Share Redis subscriptions per gateway replica from first listener to last disconnect. Forward full `candle` events without party or order identifiers.
- [x] Exercise two gateway replicas and a slow browser. Only the slow connection closes under the existing buffered-byte policy. A Redis outage leaves ingestion and history running. Rebuild and signal `stream-state` recovery without waiting for another trade.

**Plan** — [Redis publication](../../plans/market_ticker/04-redis-hot-storage-and-pubsub.md) · [Gateway protocol](../../plans/market_ticker/06-api-gateway-websocket-fanout.md) · [Backpressure](../../plans/market_ticker/07-slow-client-and-backpressure.md)

## Task 6 — Replace demo candles with the platform-wide web chart

**Repository** — `frontend-web`

**Outcome** — A trader can inspect actual executed energy prices and volumes on the [US-7.2 trading chart](../Web/stories.md).

**Acceptance criteria**

- [x] Replace `makeCandles` in the trading hook with history and the shared realtime client. Map all six timeframe controls to API intervals. Label the chart “All delivery slots”. Changing the order form's delivery slot leaves the chart request and subscription unchanged.
- [x] Plot execution-window starts in UTC epoch seconds. Display LKR/kWh and kWh, converting exactly once. A 2,000 Wh fill at 4600 with a grid fee of 400 displays 2 kWh at 46.00 LKR/kWh.
- [x] Merge REST and live snapshots by interval and start, keeping the highest revision. Deliver live revision 5 before REST revision 4 and verify the correction survives. Switching timeframes cancels old requests and subscriptions.
- [x] Refresh visible history on subscription, recovery, tab return and periodic resync. Show empty, stale and error states without synthetic prices. Demonstrate reconnect and a correction to an older visible candle.

**Plan** — [Web integration and chart modes](../../plans/market_ticker/06-api-gateway-websocket-fanout.md) · [Reconnect behavior](../../plans/market_ticker/07-slow-client-and-backpressure.md)

## Task 7 — Archive closed candles and corrections in MinIO

**Repositories** — `market-ticker-service`, `gridx-infra` and the selected archive sink

**Outcome** — Historical exports can recover the latest verified version of each closed candle independently of live chart delivery.

**Acceptance criteria**

- [x] Relay immutable closed snapshots from the outbox to `market-candles` with a stable interval/start key. Mark sent only after broker acknowledgement. Retry without blocking trade ingestion.
- [x] Provision a separate sink consumer group, compatible protobuf decoding, private bucket and restricted credentials. Document file format, batching, object paths, manifests and retention. Confirm open candles never enter the archive.
- [x] Interrupt publication after broker acknowledgement and interrupt upload before offset commit. Replay duplicates and deliver a correction before its original close. Verify the archive retains each logical version once and returns the highest revision for history.
- [x] Reconcile archive coverage against TimescaleDB after a MinIO outage. Keep source records available until recovery and coverage checks pass.

**Plan** — [Archive contract](../../plans/market_ticker/05-timescaledb-historical-storage.md) · [Failure matrix](../../plans/market_ticker/08-recovery-and-failure-handling.md)

## Task 8 — Verify the complete pipeline and rehearse production recovery

**Lead** — Ticker and infrastructure, with matching engine, gateway and web integration support

**Outcome** — Operators can detect stale data, recover from failures and roll back a release with evidence that the chart and archive remain consistent.

**Acceptance criteria**

- [ ] Match real test orders in different delivery slots. Verify order, notification and ticker independently receive each fill. Compare database, Redis, REST, two web clients and the latest archived close against the same expected values.
- [x] Add Prometheus scraping, Grafana panels and alerts for lag, quarantine, close delay, live and archive backlog age, query latency and WebSocket closes. Trigger an alert and demonstrate the corresponding runbook. Exclude raw records and credentials from logs.
- [x] Measure peak throughput and p50/p95/p99 latency across all six intervals during reconnects and history requests. Record release thresholds, cache depth, grace period, correction horizon and recovery targets against the measured results.
- [x] Rehearse rebalance, graceful shutdown, database restore behind Kafka offsets and exhausted retention. Verify replay does not double count. Backfill or exclude an incomplete first window. Record recovery time and data loss against targets.
- [x] Exercise the migration, deployment and rollback sequence with one active publisher. Preserve offsets and pending work. Attach test results, dashboards and recovery steps to the ticket before enabling retention.

**Verification evidence — 2026-12-27**

- Performance: [Ticker benchmarks](https://github.com/p2p-energy-trading-platform/market-ticker/pull/10) and [Gateway benchmarks](https://github.com/p2p-energy-trading-platform/api-gateway/pull/63).
- Disaster recovery: [Recovery rehearsal](https://github.com/p2p-energy-trading-platform/market-ticker/pull/11).
- Deployment and rollback: [Rollout rehearsal](https://github.com/p2p-energy-trading-platform/market-ticker/pull/12).
- Monitoring: [Infrastructure dashboards, alerts and runbook](https://github.com/p2p-energy-trading-platform/gridx-infra/pull/22).

The completed rehearsals establish development validation results,
not production performance or recovery guarantees.

Real matching-engine integration and end-to-end verification remain
pending. Automated retention remains disabled.

**Plan** — [Architecture](../../plans/market_ticker/01-architecture-and-data-flow.md) · [Recovery](../../plans/market_ticker/08-recovery-and-failure-handling.md) · [Test matrix](../../plans/market_ticker/09-testing-and-observability.md) · [Release checklist](../../plans/market_ticker/10-production-readiness.md)

## Task 9 — Filter the chart by delivery slot (future backlog)

**Deferred beyond release 1.** Ticker, gateway and web can extend the existing chart once the platform-wide view is running.

- [ ] Build separate candle series from fills with verified `delivery_slot_start`. Keep execution time on the horizontal axis. Exclude unknown slots from filtered views while retaining those fills in the platform-wide series.
- [ ] Carry the slot through storage identity, cache, history requests and live subscriptions. Verify two slots sharing one execution window remain isolated.
- [ ] Add a dated slot selector defaulting to “All delivery slots”. Change history and live subscriptions together. Switching back restores the complete chart and ignores late responses from the previous selection.

**Plan** - [Future chart behavior](../../plans/market_ticker/06-api-gateway-websocket-fanout.md)
