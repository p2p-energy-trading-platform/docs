---
connie-title: Market Ticker Recovery and Failure Handling
---

# Recovery and failure handling

The proposed consumer processes Kafka records at least once. The database transaction makes each accepted trade affect the chart once. Kafka offset commits, Redis publication and MinIO uploads complete separately. Their recovery paths have different guarantees.

## Crash boundaries

| Last completed step | On restart | Expected result |
|---|---|---|
| Polled a fill, database commit failed or outcome unknown | Resume at the last committed Kafka offset. Retry the complete transaction. | Either the first attempt committed all windows or replay applies them. |
| Database committed, offset commit failed | Re-read the fill and compare stored identities. | Identical trade is a no-op. Advance the offset without increasing volume or revision. |
| Invalid record quarantined, offset commit failed | Reuse the unique source coordinates. | One quarantine entry. No partial candles. |
| Offset committed, Redis write failed | Drain `live_pending` from database state. | The REST chart stays readable. A reconnect can miss intermediate revisions. |
| Window closed, process died before producing | Retry the immutable `candle_outbox` row. | One logical close revision, possibly delivered several times. |
| Broker acknowledged, relay died before marking sent | Resend the same key and revision. | Archive deduplicates that version. |
| Sink uploaded an object before committing its offset | Reconcile the object manifest and retry idempotently. | No additional logical rows in historical reads. |

## Normal restart or rebalance

1. Load validated config, check database schema and start the gRPC server as not serving. Treat a missing migration as a deployment error. Never initialize an empty history over a known data loss.
2. Check the ticker group's committed positions against the retained range of every `trade.executed` partition. Record the starting offsets for an approved first load. If offsets are missing unexpectedly or older than retention, stop and investigate.
3. Resume from committed offsets. Open windows, first and last execution keys, revisions, trade identities and pending publications already live together in TimescaleDB. Restore Redis from the [recent window query](04-redis-hot-storage-and-pubsub.md) and resume both publishers.
4. Compare progress against a captured set of stable end offsets before declaring initial catch-up complete. Hold closing work until the [close conditions](03-candle-aggregation.md) are met. Resume overdue closes even on idle partitions.
5. During reassignment, finish or roll back bounded in-flight work. Commit only durable records while still assigned. Always release the rebalance block. A new owner uses the shared database and committed offsets, never the former process's memory.

## Dependency failures

| Failure | Action | Recovery check |
|---|---|---|
| Kafka input unavailable | Back off with jitter. Pause finalization if stable progress cannot be measured. Mark ingestion stale. | All partitions progress to the saved offsets. |
| TimescaleDB unavailable | Stop advancing input. Roll back failed transactions and return unavailable for reads. Never fall back to Redis-only acceptance. | Database probe and a full write transaction succeed. Lag drains without a volume jump. |
| Redis down or flushed | Keep durable ingestion and history running. Report the live interruption, rebuild and send a refresh signal. | Cached starts and revisions match database rows. A connected client refetches without requiring a new fill. |
| Gateway restarts | Web obtains a fresh ticket, resubscribes and refreshes visible history. | A late REST page cannot erase a newer update. |
| Output Kafka unavailable | Retry outbox rows with bounded backoff and alert on backlog age. | All close versions receive acknowledgements. |
| Sink or MinIO unavailable | Let the sink lag. Retain published outbox rows long enough for repair. | Verify object coverage and highest revision per candle before cleanup. |

Monitor free database space. When pending work approaches the safe storage limit, pause intake and alert while Kafka still retains the missing records. Resume after draining or adding capacity. Never drop an unsent close to make room.

## Repair and retention

**Bad record.** Use source coordinates and the stored reason to distinguish decoding errors, invalid fills and conflicting identities. Fix the source or decoder, then replay the authorized record through the same validation path. Mark quarantine resolved after successful processing. If a producer changes a previously accepted trade, reconcile the discrepancy before changing the chart.

**Restored database.** Group offsets can be ahead of a restored backup. Stop writers, archive current progress and restore the full schema, including pending work. Use offsets captured **before** the consistent backup snapshot as a conservative replay point. Rewind only the ticker group. Reconcile emitted revisions against retained outputs before resuming publication. If replay would reuse a published revision for different content, rebuild in isolation and issue a higher correction after comparison.

**Missing history.** A new group can only read retained records. If retention begins partway through a candle, backfill the missing executions from a verified source or exclude incomplete windows from the chart. Record the earliest complete start per interval. Neither cached candles nor archived aggregates can reconstruct the individual fills. Block an unsupported replay instead of presenting a partial candle as complete.

Set the supported replay horizon from input retention, maximum outage, catch-up time and backup age. Retain trade and event identities for every record that can be reapplied. Keep enough detail for accepted late corrections. Route older fills to reconciliation before mutating any interval. Verify restore and correction drills before enabling automated retention.

## Graceful shutdown

Mark gRPC not serving, stop new polls and close scheduling, finish or roll back the current transaction and attempt a bounded offset commit. Release blocked rebalances, drain publishers to a deadline and leave unfinished work durable. Stop servers and close Kafka, Redis and database clients after workers exit. The gateway separately closes its subscribers and sockets on shutdown.
