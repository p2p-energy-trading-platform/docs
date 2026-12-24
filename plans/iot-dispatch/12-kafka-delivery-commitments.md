---
connie-title: GridX Kafka delivery commitments from Order to IoT
---

# 12 · Kafka delivery commitments

[Scope](01-scope-and-decisions.md) · [Message fields](03-contracts.md) · [Reservations](07-order-reservations.md) · [Controller](08-automatic-dispatch.md) · [Release tests](11-delivery-schedule-and-tests.md)

**Owners** — Order maintains the authorized quantity and limits. Kafka transports changes. IoT maintains a durable local copy and controls the device from telemetry. Infrastructure provisions the topic and permissions. Financial settlement continues independently.

## 1. Define the unit of work

Publish one complete state per **device order**, keyed for Kafka partitioning by meter ID. One order may have several fills. A trade between a battery seller and an EV buyer affects two orders and creates two independent targets. Ordinary Household BUY and Solar SELL have no device commitments, but their order updates can confirm the other party's device fill.

| State | Order publishes when | IoT behavior |
|---|---|---|
| WAITING | Device space or energy was reserved but no fill is confirmed | Store the row. No power command. |
| READY | Confirmed Wh are positive and the authorization and limits are valid | Schedule the UTC slot. Evaluate now only if already inside it. |
| SUSPENDED | Evidence conflicts, authorization is withdrawn or an order requires reconciliation | Invalidate pending starts and request Stop for a running target. Retain progress and the reason. |
| CLOSED | No quantity remains after a terminal zero-fill outcome, or the slot has ended | End execution and retain the final state. Never restart this order. |

A later READY revision can clear an Order suspension. Only the owner can clear a local user Stop or EV reconnect pause. A filled order can be READY hours before delivery. Cancelling its unfilled remainder leaves the confirmed quantity intact. IoT enforces slot end locally even if CLOSED is delayed.

## 2. Order captures changes transactionally

Use a small durable queue of affected order IDs so incoming trade and order-state transactions can finish without waiting for a Kafka acknowledgement. Include work for future slots. No repeated fleet scan is needed.

1. In the same database transaction as a relevant write, upsert a pending change for each affected device order. Track a generation and the oldest outstanding change time. Increment generation on every enqueue. Preserve the oldest time until processed. For slot expiry use the existing due-reservation cleanup worker.
2. Trigger on creation, a new recorded trade, either side's quantity or reconciliation change, cancellation, expiry, reservation changes and corrections. Find counterpart device orders through recorded trades on both buy and sell IDs. When a later hold changes, also enqueue **earlier unexpired orders on that asset whose limits depend on it**. Record work before terminal early returns. Rollback removes the pending work too.
3. A worker claims pending IDs in bounded batches. Under the existing meter serialization rules, re-read consistent committed facts, including the current generation. Update the authoritative snapshot, insert its immutable outbox row and clear only the processed generation in one transaction. On concurrent change retry with the newer generation. Use bounded leases, conditional writes and a consistent lock order. Do not hold queue locks while waiting for a meter lock.
4. Compare business fields before assigning a revision. A changed state, reason, quantity or protective limit gets the next revision. An unchanged result emits nothing. Preserve the latest revision even when published rows are pruned. Never derive revision from a timestamp, Kafka offset or one side's order sequence.

### Calculate eligible Wh and limits

- Join trades to both orders. Apply the same quantity and reconciliation checks as Order's `SettleNextTrade` without filtering on financial completion, retries or billing locks. Each side's original quantity minus remaining quantity must cover the sum of trades recorded for that side. Aggregate before joining to avoid duplicating Wh.
- Count a trade ID once per participating device order. A trade may arrive before either state update. Preserve previously confirmed fills during ordinary arrival skew and wait to include new quantities until both sides confirm them. Suspend on a dispute, a contradictory update or a decrease in confirmed quantity. Never authorize more than the order or its remaining physical hold.
- SELL floor = owner's reserve Wh plus all later live export holds and their household allowances on the same battery. BUY ceiling = verified capacity Wh less later live charging holds on that asset. Send absolute limits and the current order's allowance separately. Validate against [the independent budgets](07-order-reservations.md). Changes to future reservations must propagate even when no new trade occurs.
- After closure, late evidence may update reported Wh in a higher CLOSED revision. It cannot authorize another run.

**Example.** An order requests 1,000 Wh. A first fill yields READY at 400 Wh. A second yields READY at 700 Wh. Cancellation releases 300 unfilled Wh. A later booking can raise this sale's protected floor without changing the 700 Wh target. IoT retains the original meter baseline through every revision.

## 3. Publish through an isolated outbox

Add a delivery snapshot keyed by order ID and a separate delivery outbox with unique event UUID and unique (order ID, revision). Store meter key, serialized protobuf, creation time, attempt count, retry deadline, lease and acknowledgement time. Reuse the existing Order relay's claim, trace header, synchronous batch publish and retry patterns. Generalize the store interface or extract shared helpers. Keep claims and retries independent of order acceptance and cancellation.

Publish the oldest outstanding revision for an order first. Mark it published only after broker acknowledgement. A crash after publish can resend the same UUID, revision and payload. Use a bounded retry policy with alerts for stuck rows. Never discard a suspension to unblock later changes.

Provision `order.delivery_commitment.v1` with delete retention, initially seven days, exceeding the 24-hour booking horizon and expected recovery period. Size storage and partition count from load tests. Keep meter partition routing stable. Do not compact by meter key because different future orders share it. Restrict writes to Order and reads to the IoT delivery group. No MQTT connector is needed for this topic.

## 4. Apply in IoT before acknowledging Kafka

Use a dedicated group such as `iot-delivery-v1`. Reuse partition workers and explicit offset commits. Keep the consumer separate from telemetry so a failed delivery message cannot stop meter ingestion. All replicas share PostgreSQL.

- Store latest state by order ID with revision, event ID, semantic fingerprint, partition, slot, meter, owner, asset, direction, confirmed Wh, limits, reason and next evaluation time. Keep execution progress, baseline and user overrides separately. Index due rows and guard against two executable orders on one meter and slot.
- Validate the protobuf, key, identity, state, window and bounds. Apply complete newer snapshots, ignore older revisions and identical duplicates. Equal revision with different contents is a conflict. Quarantine conflicting or undecodable data durably and block the affected order or partition until repaired. Never let a duplicate reset an override.
- In one transaction update the projection, flag affected runs for immediate evaluation and store partition progress. On suspension or closure invalidate pending starts and queue a higher device revision Stop for an affected active run. Use the same lock order as the controller. Commit Kafka offsets only up to contiguous durable processing. On transient storage failure retry without advancing past the failed record.
- A commitment revision applies to one order. A device command revision applies to one asset across all its orders and manual runs. Never substitute one for the other. A late closure for an earlier slot cannot stop a different order's run.

## 5. Keep authorization current during outages

An unchanged order can be quiet for an entire slot. Consumer lag alone cannot detect a stalled Order publisher. Use lightweight **partition progress markers** on the same Kafka topic. These are proposed operating defaults.

- Every five seconds one elected relay records a source check time and verifies that no committed pending changes or unpublished delivery rows from before that time remain for the partition. Include leased and retrying work. Use the same stable partition mapping as the producer. Publish the marker explicitly to that partition only after the earlier writes have been acknowledged. If the source check fails, withhold the marker. Preserve the original check time on retry.
- IoT processes markers in partition order. Only a fresh, successfully applied marker with no unresolved processing gap permits starts and renewals. Use source time, bounded clock skew and a proposed 15-second freshness window. A replayed old marker cannot extend authority. Keep this check in the local worker and the command publisher.
- On stale progress, stop renewing affected runs and request Stop. Bound each nonzero automatic command by the earliest of its normal expiry, slot end and marker freshness deadline. If Kafka is down the simulator still stops locally. Restore eligibility only after catch-up and fresh checks. Healthy partitions continue independently.

This adds one small control record per healthy partition per interval regardless of house count. Only changed commitments carry device data. The five-second feedback loop remains local to IoT.

## 6. Recover and scale

On normal restart restore PostgreSQL state and resume from committed offsets. On assignment or rebalance gate execution until the partition has processed through its startup end offset and a fresh marker. Use shared lease generations to fence stale workers. Never start a device directly from replay.

If the projection is lost, disable dispatch, replay retained events into a clean projection from the earliest available offsets, catch up, verify current slots and enable only with intact execution evidence. If retention is insufficient, run an Order-side rebuild that republishes complete current and upcoming snapshots with higher revisions, including closures for obsolete records. Drain the rebuild through fresh markers before enabling control. A missing run baseline or user override history requires review before resuming. Kafka replay cannot reconstruct local consent overrides. No gRPC fallback is required.

Benchmark 1,000 and 10,000 active houses with varied device participation. Include a synchronized slot boundary, many partial fills, a delayed partition and a restart. Measure pending work age, acknowledgement latency, consumer lag, marker age, due-run delay, database lock waits and late commands. Batch reads of local state and telemetry, cap worker concurrency and stagger evaluations within the device deadline. Measure normal runs and backlogs separately. House count alone does not establish throughput.
