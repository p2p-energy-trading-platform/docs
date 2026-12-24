---
connie-title: IoT Dispatch - Implementation Stories
---

# IoT dispatch implementation stories

The [IoT dispatch plan](../../plans/iot-dispatch/01-scope-and-decisions.md) covers owner-controlled simulated batteries and charge-only EVs, source- and destination-specific orders, automatic dispatch following confirmed fills, and measured delivery reports. **Release 1 ships the entire agreed plan in one release.** Household BUY and Solar SELL retain their existing behavior; a Battery/EV BUY charges the chosen device and a Stored battery SELL supports site export, only with explicit per-order authorization. Payment remains per confirmed fill, independent of measured delivery. No automated bidding, combined-source orders, multi-battery coordination, V2G, physical-device integration or automatic financial adjustments are included.

Build on the existing [IoT ingestion stories](../iot-ingestion-dispatch/story.md), [simulator stories](../iot_simulation/stories.md) and established Order/Billing services; this document tracks the dispatch extensions and their cross-service integration.

## Delivery order

| Story | Deliverable | Lead | Depends on |
|---|---|---|---|
| Task 1 | Compatible order, dispatch and delivery contracts; shared fixtures | Protobuf, Order, IoT, gateway and infrastructure | Can start immediately |
| Task 2 | Bounded simulator execution and charge-only EV model | Simulator | Wire contracts from Task 1 |
| Task 3 | Owner-only discovery, enrollment and trusted storage snapshots | IoT | Task 1 |
| Task 4 | Storage availability quotes and reservation schema | Order | Task 1; snapshot fixtures from Task 3 |
| Task 5 | Atomic device reservations, lifecycle and manual-window grants | Order | Task 4 |
| Task 6 | Durable manual commands, receipts and Stop | IoT | Tasks 1–3 and manual-window RPCs from Task 5 |
| Task 7 | Transactional delivery commitments and partition progress | Order and infrastructure | Tasks 1 and 5 |
| Task 8 | Replay-safe local commitment projection and stream fencing | IoT | Task 1; fixtures from Task 7; Stop path from Task 6 |
| Task 9 | Durable automatic controller, deadlines and owner overrides | IoT | Tasks 3, 6 and 8 |
| Task 10 | Automatic charging for Battery and EV purchases | IoT and simulator | Tasks 2, 5 and 9 |
| Task 11 | Export-feedback control for stored-energy sales | IoT and simulator | Tasks 2, 5 and 9; measurement primitive from Task 12 |
| Task 12 | Measured delivery reports and unchanged wallet settlement | IoT, Order and Billing QA | Task 9; Tasks 10–11 for end-to-end verification |
| Task 13 | Authenticated device, order and delivery gateway routes | Gateway | Task 1; relevant service APIs from Tasks 3–6, 9 and 12 |
| Task 14 | Complete Devices, Trade and Order History experience | Web | Task 13; mocked contract fixtures from Task 1 |
| Task 15 | End-to-end release verification, observability and recovery | Integration lead and all workstreams | Tasks 1–14 |

Publish contracts and fixtures on day one. Simulator execution, IoT enrollment, Order quotes and gateway/web scaffolding can proceed in parallel against them. Implement the export integration primitive and its unit tests early in Task 12 so Task 11 can use it; final reporting verification follows both controller directions. The [two-week plan](../../plans/iot-dispatch/11-delivery-schedule-and-tests.md) assumes four parallel workstreams over ten working days and a working local stack. Demonstrate both automatic directions by day seven and reassess if either is missing. Release only after the full T01–T28 integration checklist passes; no functional work is deferred to a later release.

## Task 1 — Publish compatible dispatch and delivery contracts

**Repositories** — `protobuf`, `go-sdk`, `typescript-sdk`, `gridx-infra`, `docs`

**Outcome** — Order, IoT, simulator, gateway and web can implement against shared contracts and fixtures without breaking existing registration, trading or wallet clients.

**Acceptance criteria**

- [ ] Extend the Order v1 request, detail and history using unused protobuf field numbers for normalized `SellSource`, `BuyDestination`, asset ID, explicit dispatch authorization and optional reserve basis points. Preserve existing enum defaults, field tags, topics and legacy binary clients. Define `GetBuyAvailability`, `GetSellAvailability`, and internal `AcquireManualWindow` / `CloseManualWindow` RPCs with the agreed fields and stable reasons.
- [ ] Define IoT dispatch RPCs for discovered assets, provisioning, trusted storage snapshots, create/get/list commands, delivery reports and Resume. Separate authenticated internal operations from owner-facing queries; use UTC timestamps, integer Wh and finite kW. Regenerate and publish the Go and TypeScript SDKs in the current v2 line; record pinned versions.
- [ ] Define binary `DeliveryCommitmentEvent` with full snapshots and partition progress markers in the Order v1 package. Include stable event/order identities, revisions, meter/owner/asset binding, slot, direction, consent, cumulative confirmed and held Wh, state/reason, capacity and explicitly present directional protection limits. Validate absence separately from zero. Exclude counterparty and financial details.
- [ ] Agree the required signed floating-point storage command, absolute expiry, monotonic asset revision, floor/ceiling and correlated `BATTERY_COMMAND_STATUS` receipt. Preserve `ACTIVATE_METER` / `METER_REGISTERED` and the existing JSON Kafka–MQTT command and response routes.
- [ ] Provision `order.delivery_commitment.v1` with stable meter-key partition routing, delete retention (initially seven days), Order-only writes and IoT delivery-group reads. No MQTT connector for commitments and no compaction by meter. Capture the working activation baseline and publish shared cross-language fixtures for signed fractional/zero power, stale revisions, plug state, availability, fills, directional bounds, markers and expired slots.

**Plan** — [Scope and decisions](../../plans/iot-dispatch/01-scope-and-decisions.md) · [Baseline defects](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Contracts](../../plans/iot-dispatch/03-contracts.md) · [Kafka commitments](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 2 — Execute bounded battery and EV commands in the simulator

**Repository** — `iot-simulation`

**Outcome** — The simulator accepts valid fractional storage targets, enforces safety and deadlines locally, and reports what actually happened even when the backend or browser disconnects.

**Acceptance criteria**

- [ ] Add a deterministic 40 kWh EV fixture (50% initial SoC, 7.2 kW charging, zero discharge) with a stable ID alongside an existing stationary battery. Migrate existing SQLite seeds idempotently; persist plug state and expose a test unplug/replug switch. Emit explicit `plugged_in` and `v2g_capable=false` in the appropriate messages; leave a disconnected EV visible.
- [ ] Subscribe at MQTT QoS 1 and strictly validate the supported action, binding, finite signed `power_kw` (required, including zero), timestamps, safe positive revision and whole-Wh bounds. Require a charging ceiling; retire unversioned storage targets. Reject unknown devices, negative EV power, unplugged starts and expired/future starts outside tolerance. Keep registration working.
- [ ] Migrate SQLite to persist each asset's highest revision, command ID, payload fingerprint, times, bounds, target, state and receipt. Persist before acknowledging. Replay an identical revision without reapplying; reject divergent or older revisions. Honor a newer valid Stop with explicit zero even if delayed; older starts or Stops cannot overwrite newer state.
- [ ] Apply energy only during normal ticks and within the exact valid time overlap. Clamp directional power and unrounded internal energy to capacity, floor and ceiling. Positive charges, negative discharges, zero clears target and applied power. An unplug on any tick stops an EV immediately; reconnect does not restart it. Never exceed the authorized deadline or simulate energy for downtime.
- [ ] Persist SoC and run state together on every affected tick. Emit correlated ACCEPTED, APPLIED, STOPPED, ENDED or REJECTED receipts with applied power and stable terminal reasons. Already-at-limit devices end without falsely reporting applied power. On restart fail idle with RESTARTED, preserve revision, clear legacy/expired targets and replay terminal evidence after reconnect.
- [ ] Exercise registration, duplicate/reordered commands, fractional power and Stop through the bridge. With 1 kW solar and 2 kW load, +1.25 / −1.25 / 0 kW produce −2.25 / +0.25 / −1 kW net. A 2 kW discharge for 90 seconds loses 50 Wh; with only 25 Wh above the floor it stops at 25 Wh. Test charge ceilings, expiry, network loss and a crash immediately after Stop (T02, T03, T20).

**Plan** — [Critical simulator defects](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Simulator execution and receipts](../../plans/iot-dispatch/05-simulator-execution.md)

## Task 3 — Enroll discovered storage devices and expose trusted snapshots

**Repository** — `iot-ingestion-dispatch`

**Outcome** — An approved primary owner can explicitly add a recently observed battery or EV once; Order can quote only trusted, currently authorized devices.

**Acceptance criteria**

- [ ] Preserve meter activation and separate heartbeat discovery from enrollment. Upsert matching discovery and registered observations monotonically, including unchanged capabilities; enforce existing identity-conflict checks. Retain EV plug and capability flags through durable telemetry, Redis and owner-scoped live reads.
- [ ] Implement owner-scoped `ListDiscoveredAssets` using approved PRIMARY_OWNER claims, house binding, exclusion of registered devices and a configurable three-heartbeat observation window. Reject empty identity; suppress expired discoveries and keep unsupported types read-only. Heartbeat receipt time alone cannot establish fresh measurement evidence.
- [ ] Implement transactional `ProvisionAsset`: lock/recheck claim, house and observation, validate recent matching storage reading, supported type, finite capacity and limits, then atomically register asset and audit owner, claim, observed identity, request key and timestamp. Permit an unplugged EV with explicit plug state, positive charge capability and zero discharge. Concurrent/replayed Add yields one enrollment; conflicting identities fail.
- [ ] Require explicit confirmation of previously registered assets lacking an audited enrollment, using fresh registered heartbeat evidence. Keep discoveries for history. Require fresh authority on every snapshot, start and renewal; on transfer or loss, suspend old binding, stop old run, restrict history to the original owner and require new-owner confirmation without transferring consent.
- [ ] Implement service-authenticated `GetStorageSnapshot` with resolved owner, meter, grid, enrollment, liveness, capacity, SoC/stored Wh, directional limits, applied power, net/load, measurement time/sequence and plug state. Restrict owner reads and internal RPCs; keep anonymous MQTT local only and require authenticated restricted shared-deployment access.
- [ ] Test pending/approved/other users, wrong house, contradictory type, unchanged/stale heartbeat, stale telemetry, transferred claim and duplicate Add. Registered assets appear once in GetHouse; activation, heartbeat, reading and enrollment never create storage commands (T01, T14, T20).

**Plan** — [Baseline and authorization](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Storage contracts](../../plans/iot-dispatch/03-contracts.md) · [Device provisioning](../../plans/iot-dispatch/04-device-provisioning.md)

## Task 4 — Quote sellable energy and chargeable space from trusted inventory

**Repository** — `order-service`

**Outcome** — Traders receive a source-specific or destination-specific maximum before submission, based on measured storage and existing reservations rather than predicted energy.

**Acceptance criteria**

- [ ] Normalize omitted BUY to Household and omitted SELL to Solar; validate side-specific fields, reject unknown enums, require registered matching device and consent for device orders, and restrict SELL to stationary batteries. Preserve trading/participant resolution, ordinary credit checks, Solar rated-capacity allocation and its 60-second freshness rule. Allow a battery-only house with zero rated solar. Apply online, idle and fresh device snapshot checks (15 seconds old at most, five-second future skew), including explicit connected EV status.
- [ ] Add additive migrations for nullable order selection/consent metadata, device reservations and meter control/generation/manual-window state. Preserve old orders as Household/Solar and existing solar tables. Store requested/held Wh, direction, slot, asset, verified capacity, snapshot time, allowance, reserve and release reason; enforce bounds, indexes and one live device reservation per meter/slot.
- [ ] Calculate Battery/EV BUY availability from floor(capacity Wh) minus conservatively rounded occupied Wh and all live charging holds across slots; cap by charge power × 0.5 h, 20,000 Wh and round down to 100 Wh. Keep credit affordability separate. A 10 kWh battery at 60%, 4 kW charge limit and 2,500 Wh already reserved quotes 1,500 Wh; releasing 500 Wh restores the 2,000 Wh slot cap.
- [ ] Calculate Battery SELL availability from stored Wh less ceiling-rounded reserve and all live export holds plus allowances, subject to discharge power and a household allowance of ceil(max(configured 0.5 kW minimum, measured load) × 500 Wh/kW). Assume zero future solar, reject invalid load, subtract the allowance from energy and power limits, cap at 20,000 Wh and round down to 100 Wh. For 10 kWh at 70%, 20% reserve, 4 kW limit and 1 kW load, quote 1,500 Wh.
- [ ] Keep charging space and export energy budgets independent; pending purchases or future sales never create capacity in the opposite direction. Lock the reserve basis points across live export holds and allow only one battery with live holds per meter, while independent EV BUY holds remain possible. Return a useful zero and reason (including unplugged, stale, reserve locked or insufficient capacity); previews never mutate inventory.
- [ ] Return agreed quote fields, measurement time, eligibility, applicable protected quantities and plug state. Test zero/100% reserve, malformed snapshots, 100 Wh minimum, power and time caps, unchanged Solar/Household behavior and the zero-solar fixture (T04, T05, T16, T19, T20).

**Plan** — [Order contracts](../../plans/iot-dispatch/03-contracts.md) · [Eligibility, formulas and schema](../../plans/iot-dispatch/07-order-reservations.md)

## Task 5 — Commit and release reservations atomically and grant safe manual windows

**Repository** — `order-service`

**Outcome** — Concurrent bookings, fills, cancellations, manual actions and retries cannot double-reserve energy or charging space, consume another slot's protected inventory or duplicate wallet holds.

**Acceptance criteria**

- [ ] Recheck the original idempotency key before new capacity checks; extend device fingerprints with normalized selection, asset, consent and applicable reserve without changing legacy ordinary fingerprints. Persist and return selection in details/history. Preserve 100–20,000 Wh in 100 Wh steps, future half-hour UTC slots and 24-hour horizon.
- [ ] Serialize all order types and device mutations under the same meter lock with a consistent meter-first order. Capture generation before fetching trusted snapshot outside the transaction, then recheck generation, freshness, activity cutoff, current slot/manual window, conflicts and all live holds. Retry stale generation with a fresh snapshot. Exclude any other live or filled order in a device slot in either direction; reject new device bookings during active delivery/manual windows and require fresh idle telemetry after activity ends.
- [ ] Write source-specific order, history, reservation, existing order outbox and device delivery change atomically. Reserve precisely requested charge Wh or requested export Wh plus one stored household allowance. Keep existing BUY credit intent, bounded ReserveCredits and orphan cleanup, including rollback if Billing rejects or commit response is lost. Ordinary orders keep the existing allocator/credit path; placement never issues a device command.
- [ ] Preserve full holds while further fills are possible. On terminal zero-fill rejection/cancellation release all; on partial terminal outcome release only unfilled Wh and keep one SELL allowance if any fill remains. Keep filled holds through the slot independently of wallet state. Close due holds once after restart or deadline and require post-slot idle evidence before reuse. Reconcile drift, suspend conflicting evidence and preserve conservative holds; never reopen dispatch after expiry. Update device holds before terminal BUY early return; bypass solar release for battery SELL.
- [ ] Implement durable internal manual-window grants and closes under the meter lock: block manual discharge against export holds and manual charge against charge holds on the asset; permit helpful opposite-direction operation only before the next device slot (including tolerance). Block all manual starts during active device slots and new device reservations during a live window. Use fixed command UUID/deadline, idempotent decisions, correlated close or deadline plus tolerance, and persisted last activity cutoff. Ignore stale closes and never reopen a closed grant.
- [ ] Race booking in both directions and across ordinary/device orders, reverse slot order, race manual starts against reservations, retry identical keys and reject changed source. The 10 kWh SELL example permits 1,500 + 1,500 + 500 Wh across slots (5,000 Wh held including allowances); 600 Wh for the third slot fails. Two competing 1,500 Wh BUYs against 1,500 Wh headroom permit only one. Verify partial cancellation, terminal-before-trade replay, credit failure and uncertain commit (T04–T09, T13, T16–T19).

**Plan** — [Reservations and lifecycle](../../plans/iot-dispatch/07-order-reservations.md) · [Manual-window protocol](../../plans/iot-dispatch/06-manual-dispatch.md) · [Commitment capture](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 6 — Deliver manual Charge, Discharge and Stop through one durable command writer

**Repositories** — `iot-ingestion-dispatch`, `order-service`, `iot-simulation`

**Outcome** — An owner can issue a bounded manual command and observe correlated execution status; a Stop remains available even when telemetry, Order or publication is unavailable.

**Acceptance criteria**

- [ ] Validate current owner/enrollment and asset binding, live meter and fresh valid snapshot for starts, finite positive magnitude within directional limit, 5–1,800 second duration and 0–10,000 bps discharge reserve (default 2,000). Reject empty/full/no-movement or overlapping starts, EV discharge and missing/false plug state; recheck before publish. Apply a ceiling of full capacity for manual charge and ceil(capacity Wh × reserve bps / 10,000) floor for manual discharge.
- [ ] Persist the command intent and fixed deadline before requesting the Order manual-window grant outside the IoT transaction. On retry use the same UUID/deadline and verify an unexpired grant and current intent before enqueueing. Stop supersedes pending grants; close unused grants and close published grants only with correlated terminal idle evidence or timeout plus tolerance. An outage cannot strand a permanent grant. A new manual start fails closed if Order is unavailable.
- [ ] Add PostgreSQL asset control state, immutable commands, unique asset/revision and owner/idempotency key, normalized fingerprints, command outbox and receipt audit. Allocate monotonically increasing asset revisions under lock, never resetting across enrollments. Atomically persist sendable command and immutable payload. Identical key returns original result even if asset changed; changed request conflicts.
- [ ] Publish through the existing Kafka–MQTT bridge, keyed by resolved meter; use required float64 power without omitempty, absolute expiry and directional bounds. Claim due rows with bounded leases/backoff, prioritize Stop, skip stale, superseded or expired starts and retry with identical payload. Stop requires owner authority and identity only; bypass freshness, conflicts, Order RPCs and commitment health. Persist slot override with zero intent for current delivery (Task 9).
- [ ] Consume `BATTERY_COMMAND_STATUS` alongside registration responses. Deduplicate, validate identity/revision, preserve audit evidence and never regress terminal state. Kafka ACK means published, not applied. Provide create/get/list command state and active run; distinguish pending publication, waiting for device, running, stopped, ended, rejected and unconfirmed. Return HTTP 202 via gateway after durable acceptance; show last measured power when receipt is missing without inferring execution from zero alone.
- [ ] Test duplicate clicks, two tabs, lost acknowledgement, Kafka outage, expired command, Stop awaiting grant, crash after grant, stale close, offline Stop and overlapping commands. Verify local deadline prevents stranded targets and owner control works without an open browser (T02, T03, T07, T11, T14).

**Plan** — [Command protocol](../../plans/iot-dispatch/05-simulator-execution.md) · [Manual dispatch and recovery](../../plans/iot-dispatch/06-manual-dispatch.md) · [Order manual windows](../../plans/iot-dispatch/07-order-reservations.md)

## Task 7 — Publish authoritative delivery commitments and source progress

**Repositories** — `order-service`, `gridx-infra`

**Outcome** — Every change to a device order's confirmed target, authorization or protected limits reaches IoT reliably, without coupling physical execution to financial settlement or polling the Order fleet.

**Acceptance criteria**

- [ ] Capture pending changes in the same transaction as creation, recorded trades, either side's quantity/reconciliation update, terminal/cancellation, expiry, reservation changes and corrections. Include counterpart device orders from recorded trades and earlier unexpired orders whose floor/ceiling depends on a later hold. Maintain generation and oldest work time; rollback removes the work. Do not hold queue locks while waiting for meter locks.
- [ ] Claim pending IDs in bounded batches and recompute from consistent committed facts under meter serialization. Count each trade UUID once per participating device order. Require both orders' cumulative quantity confirmation using existing settlement eligibility checks independent of payment completion. Preserve earlier confirmed Wh across ordinary arrival skew; suspend on dispute, contradictions or decrease. Never authorize beyond order/physical hold. Ordinary orders may confirm the opposite device side but emit no commitment of their own.
- [ ] Persist complete WAITING, READY, SUSPENDED and CLOSED snapshots. READY requires positive confirmed Wh, valid limits and consent; zero-fill terminal outcome or slot end closes. Calculate SELL floor from reserve plus later export holds/allowances, BUY ceiling from verified capacity less later charge holds. Changes to state, reason, confirmed Wh or protection increment a durable order revision, even without a new fill; unchanged facts emit nothing. Late closed evidence may revise reporting but never reactivate.
- [ ] Atomically persist snapshot and isolated immutable delivery outbox row and clear only the processed generation. Relay oldest outstanding revision per order first with stable meter key, UUID and binary payload, retaining revision after pruning. Reuse bounded publication retries, leases and trace headers independently of existing order outbox; mark sent only after broker ACK. Alert on stuck work; never skip suspension.
- [ ] Every five seconds one elected relay checks each partition for all earlier committed pending changes and unpublished rows, including leased/retrying work. Publish a progress marker explicitly to that partition only after preceding work is acknowledged; withhold on failed check and retain original source-check time on retry. A quiet healthy partition remains fresh without per-house refresh messages.
- [ ] Verify trade-first/state-first arrival, 400 then 700 Wh cumulative targets, partial cancellation retaining 700 Wh and revised protection from another slot, cross-meter battery SELL/EV BUY, retries after ACK and financial retries. Demonstrate that unavailable relay on one partition does not falsely refresh its marker or stop ordinary settlement (T08, T09, T22–T26).

**Plan** — [Order-to-IoT contract](../../plans/iot-dispatch/03-contracts.md) · [Reservation impacts](../../plans/iot-dispatch/07-order-reservations.md) · [Transactional commitments, outbox and progress](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 8 — Project commitments locally with replay and partition-health fencing

**Repository** — `iot-ingestion-dispatch`

**Outcome** — IoT can evaluate each due meter from a durable local view, with current authorization established by Kafka progress rather than fleet-wide RPCs.

**Acceptance criteria**

- [ ] Run a dedicated delivery consumer group (e.g. `iot-delivery-v1`) and binary decoder separate from existing telemetry/response JSON consumers. Reuse partition workers, bounded queues, manual commits and rebalance callbacks. Store latest snapshot by order ID with revision, semantic fingerprint, event ID, partition, binding, slot, state, confirmed quantity, limits, reason and due time in shared PostgreSQL; keep execution history/overrides separate and index due rows.
- [ ] Validate key, protobuf, identity, authorization, state, interval and bounds. Apply complete higher revisions; ignore older and identical duplicates; quarantine conflicting equal revisions/undecodable records durably and fence affected order or partition until repaired. Guard against two executable device orders on one meter and slot. Incoming snapshots never reset local execution or owner override history.
- [ ] Atomically update projection, run wake-up and partition progress before acknowledging contiguous durable offsets. Retry storage failure without skipping. On SUSPENDED/CLOSED invalidate pending starts and queue a higher device-revision Stop for the affected current run only; a delayed closure cannot stop another slot. Keep order revision independent of device revision.
- [ ] Permit automatic action only after catch-up on assignment/rebalance and a successfully applied fresh progress marker with no unresolved gap. Use marker source time (15-second proposed freshness and bounded skew), not receive time; replay cannot extend deadline. At slot start require a marker checked at or after the boundary. Fence stale workers using shared lease generations and check freshness/revision again when publishing.
- [ ] On stale progress stop renewing and request Stop for affected running targets while unaffected partitions continue. Restore eligibility only after catch-up/fresh markers. Recover ordinary restarts from durable projection and committed offsets; on projection loss disable dispatch and rebuild from retained Kafka or Order-side higher revisions including obsolete closures if retention is insufficient. Require intact local baseline/overrides and current slots before re-enabling. No replay-triggered actuation or fleet gRPC fallback.
- [ ] Crash after projection write before offset commit; replay revisions 1/3/2/3 and conflicting 3; block one partition while telemetry stays live; rebalance and rebuild from empty projection, including exhausted retention and closed slots. Verify one target, no override reset, no unsafe automation and no interference with telemetry or settlement (T23–T27).

**Plan** — [Kafka projection, progress and recovery](../../plans/iot-dispatch/12-kafka-delivery-commitments.md) · [Automatic dispatch scheduling](../../plans/iot-dispatch/08-automatic-dispatch.md)

## Task 9 — Schedule bounded automatic delivery and preserve owner overrides

**Repository** — `iot-ingestion-dispatch`

**Outcome** — Only a confirmed, currently authorized device order can drive one controller per meter and slot, including when the browser is closed; Stop wins over later fills, retries and restarts.

**Acceptance criteria**

- [ ] Maintain a durable run per meter/slot/order with owner/asset, direction, first activation and stored-energy baseline, cumulative target, measurement cursor/progress, lease generation, override, last command, risk and reason. Claim due local rows every five seconds in bounded batches; wake on target change/suspension/closure. Only READY, positive confirmed Wh and current consent/limits, ownership, fresh telemetry and healthy stream inside the half-open UTC slot can start. Initial reading is fresh, in-slot and idle. WAITING records no start.
- [ ] Before enqueueing lock asset, run and projected commitment consistently; fence expired lease generations, validate current revision and override and attach order/revision to automatic outbox work. Recheck before nonzero publish. Skip superseded intents and recompute on latest revision. Renewals can supersede only same run. Use measured state, not last requested target.
- [ ] Use a configurable 0.1 kW deadband and 15-second max lifetime, refreshing with five seconds left. Bound nonzero expiry by issue time + lifetime, slot end and marker freshness deadline. Never extend a retried command; updated bounds, safety changes and zero bypass deadband, but already-idle runs do not emit repeated zero commands.
- [ ] Persist a user Stop override with the zero-power intent in the same asset-locked transaction, keyed by owner/meter/asset/current UTC half-hour even if awaiting first fill. Block future renewals and fills for that slot. A Stop outside it never suppresses the next slot; distinguish owner Stop, EV disconnect and ordinary controller zero. Resume only explicitly after owner, consent, active slot, telemetry, binding and remaining-time verification with an idempotent request.
- [ ] Stop renewing and enqueue higher-revision zero when telemetry, authority, commitment health, capacity/identity or execution becomes untrustworthy. Recover from worker restart using existing runs, overrides, leases and latest projection after catch-up. Preserve starting baseline across corrections/pauses/restarts; missing baseline or unresolved SELL measurement coverage blocks unsafe catch-up. Finalize at slot end even if closure is delayed; never deliver late outside the slot.
- [ ] Test late fill, user Stop before first fill and during delivery, page closure, multiple workers, stale projector, owner loss, replay, restart and explicit Resume. No ordinary BUY/Solar command, no financial cancellation, no command beyond authorization deadline (T08, T11, T14, T23, T26, T27).

**Plan** — [Local scheduling, leases and overrides](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Command writer](../../plans/iot-dispatch/06-manual-dispatch.md) · [Kafka freshness fencing](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 10 — Charge a selected battery or EV for the confirmed BUY quantity

**Repositories** — `iot-ingestion-dispatch`, `iot-simulation`

**Outcome** — A matched authorized device purchase increases that device's stored energy up to the confirmed Wh and protected charging ceiling, regardless of household net import.

**Acceptance criteria**

- [ ] Reuse the durable controller and capture initial stored Wh once after confirmation and before first authorized charge; retain it across fills, pauses, retries and restarts. Validate matching capacity, charge capability, idle initial evidence and fresh plugged-in EV state. Never route a device BUY to another device or create another order.
- [ ] Compute absolute ceiling as min(initial Wh + cumulative confirmed Wh, protected ceiling Wh). Compute remaining Wh from unrounded current stored energy and request min(device charge limit, remaining Wh × 3.6 / remaining seconds); guard nonpositive time. Publish positive power, zero floor and absolute ceiling using bounded expiry. Stop at ceiling/full/slot end, flag infeasible target and allow a later confirmed fill to raise the ceiling without resetting baseline.
- [ ] With 6,000 Wh initial energy, a 600 Wh fill permits 6,600 Wh; another 400 Wh permits 7,000 Wh. At 6,300 Wh with 900 seconds remaining the target is +2.8 kW. Replay does not raise the ceiling; cancelling a 500 Wh unfilled remainder releases only unused space. Protect other slots and ensure repeated partial ticks cannot exceed the ceiling.
- [ ] On EV plug state false/missing or disconnect receipt, stop running charge and persist pause immediately; replug alone does not resume. Explicit Resume requires fresh connected evidence and remaining time; reuse baseline or capture it on Resume if no command was previously authorized. Reject EV discharge/SELL throughout the flow.
- [ ] Verify charging under solar surplus with zero net import and that only fresh post-slot SoC can increase a later SELL quote. For a 1,000 Wh EV fill unplug at 750 Wh; restart and replug without Resume, verify idle; on explicit Resume allow at most remaining 250 Wh within slot. Test simultaneous battery seller/EV buyer, wallet retries and unchanged household behavior (T16–T22).

**Plan** — [Charging reservation](../../plans/iot-dispatch/07-order-reservations.md) · [BUY controller and EV disconnect](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Simulator limits](../../plans/iot-dispatch/05-simulator-execution.md)

## Task 11 — Discharge a selected stationary battery to support confirmed site export

**Repositories** — `iot-ingestion-dispatch`, `iot-simulation`

**Outcome** — A confirmed stored-energy sale controls net site export with feedback, while respecting reserve, household allowance, protected later holds and physical power limits.

**Acceptance criteria**

- [ ] Derive remaining target from cumulative confirmed Wh less eligible measured positive net export (Task 12), and target export kW from remaining Wh × 3.6 / remaining seconds at the last trusted sample cutoff. At zero remaining energy or nonpositive time stop before division. Do not assume missing readings are zero or count battery discharge Wh as grid export.
- [ ] Compute baseline net as measured net kW + measured signed battery kW, then needed discharge as max(0, target export kW − baseline kW). Bound the setpoint by directional device power, configured site export cap and energy above the greater of owner/protected floor and initial stored Wh − confirmed Wh − household allowance. Use the absolute floor for simulator enforcement and clamp by energy available over the command window; send negative power and full-capacity ceiling. Recompute safety bounds with verified capacity; suspend inconsistent identity/capacity.
- [ ] When solar covers the target, discharge becomes zero without an owner override. At the protected floor let solar contribute and disclose shortfall risk. Never draw later reserved energy or operate beyond the slot, even to catch up after a delay.
- [ ] Verify stable output under unchanged observations: with 1 kW solar, 1.5 kW household load and 2 kW desired export, discharge is −2.5 kW. Increase load to 3 kW and correct toward −4 kW subject to limits (3 kW cap yields 1 kW export). Test measured vs requested power, late partial fills, lower available energy, full target, zero-solar battery and changed protective floor.
- [ ] Simulate delayed fills, missing measurement coverage, stale stream and Stop/restart; pause rather than over-discharge. Verify replay preserves the initial baseline and measurement window, and future inventory remains protected (T05, T08–T12, T14, T22, T25).

**Plan** — [SELL budgeting and protected inventory](../../plans/iot-dispatch/07-order-reservations.md) · [Export feedback and bounded setpoints](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Delivery measurement](../../plans/iot-dispatch/09-delivery-and-settlement.md)

## Task 12 — Report verified physical delivery separately from financial settlement

**Repositories** — `iot-ingestion-dispatch`, `order-service`, `billing-wallet-service`

**Outcome** — Owners can see device charging or site export, shortfalls and evidence quality without changing per-fill monetary settlement or claiming energy provenance.

**Acceptance criteria**

- [ ] Implement and unit-test the reusable export integration primitive from ordered, deduplicated meter readings. Count max(0, net kW) × seconds / 3.6 Wh only inside the observation window from first confirmed active run through slot end. Integrate live until latest reading, cap each sample interval and final extension at ten seconds, retain fractional Wh and explicitly track missing leading/trailing/gap time. Recompute from stored readings when late evidence arrives; no observed in-slot confirmation means no verified delivery, not retroactive operation.
- [ ] Persist owner-scoped reports with direction, confirmed Wh, raw and attributed measurements capped at confirmed Wh, covered/unknown time, risk, state, last observation and interruption/override reasons. Compute shortfall only with complete evidence; a real zero reading is different from missing data. Do not reset the measurement cursor when additional fills arrive; preserve audit timestamps on revisions.
- [ ] For BUY, measure nonnegative increase from durable initial to eligible final same-device SoC using consistent capacity and integer rounding; use an isolatable terminal idle observation after last command and before another run. Retain connection and interruptions, raw/attributed Wh and coverage. Early ceilings on partial fills remain provisional until slot closes. Missing baseline, final reading, identity or isolation marks incomplete and withholds numerical shortfall. Show grid import separately.
- [ ] Expose delivery state for authorized future/current/closed device orders via `GetDeliveryReport`; preserve confirmed quantities on higher CLOSED revisions. No fabricated per-order delivery claim for Solar or Household. Disclose that financial settlement is not proof of physical delivery, and measured site export does not identify the origin of each Wh.
- [ ] Preserve existing trade confirmation, trade-ID wallet retries, energy price/grid fee separation, platform fees and terminal BUY unused-credit release. Financial workers do not call dispatch or alter targets; IoT never calls Billing or writes a wallet. No refund, penalty, extension or second settlement. For a 400 Wh fill at 4,600 minor units/kWh and 400 grid rate, verify LKR 18.40 energy + LKR 1.60 grid = LKR 20 before buyer platform fee, with actual Billing results.
- [ ] Demonstrate 1.5 kW export over complete 30 minutes = 750 Wh and 250 Wh short on 1,000 Wh; a long gap yields unknown shortfall. A 6,000 → 6,750 Wh battery BUY on a 1,000 Wh fill likewise reports 750 Wh added/250 Wh short if verified. Repeat with missing evidence, EV unplug, Stop, reordered trades and duplicate wallet retry. Compare financial records; none changes because of delivery (T09, T12, T13, T18, T19, T21, T22).

**Plan** — [Physical delivery and settlement](../../plans/iot-dispatch/09-delivery-and-settlement.md) · [Measurement and controller](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Reservation release](../../plans/iot-dispatch/07-order-reservations.md)

## Task 13 — Expose authenticated storage, order and delivery routes through the gateway

**Repository** — `api-gateway`

**Outcome** — The browser can use real, typed device and trading APIs with consistent authorization, idempotency and failure semantics. Coordinate with [gateway US-4.1 and US-7.3](../api_gateway/stories.md) and [Order US-10.1](../order_service/stories.md) so overlapping work is tracked once.

**Acceptance criteria**

- [ ] Add the typed Order client and dispatch bindings next to existing IoT routes with validated configuration, auth, timeouts and rate limits. Use the authenticated principal for IoT owner fields and exactly one `x-gridx-user-id` for Order; discard caller-provided identity headers. Never expose internal snapshot/window RPCs, raw MQTT, revisions, command source or measured SoC as client-controlled fields.
- [ ] Under `/api/v1/iot/houses/:houseId/assets` implement GET `/discovered`, POST `/:assetId/provision`, POST/GET `/:assetId/commands` and GET `/:assetId/commands/:commandId`. Return 202 for durably accepted commands; retain idempotency keys across timeouts.
- [ ] Under `/api/v1/orders` implement GET `/buy-availability` and `/sell-availability`, POST/GET collection, GET detail and POST `/:orderId/cancel`, GET `/:orderId/delivery` and POST `/:orderId/delivery/resume`. Register fixed paths first. Reuse cancellation idempotency and require keys for create/provision/command/resume. Distinguish waiting for delivery confirmation from zero measured delivery; read IoT reports rather than consuming Kafka commitments.
- [ ] Validate UTC slot and side/direction-specific typed inputs and retain safe 64-bit integer handling; reject invalid or unsafe values. Map invalid input to 400, inaccessible resource to 404, state/reservation conflict to 409 and unavailable dependency to 503, preserving machine-readable reasons. Keep Stop available in offline/unconfirmed states and no direct command on submission or read.
- [ ] Verify cross-user access, spoofed identity header, unavailable upstream, invalid fields, conflicting idempotency keys, timeout/retry, legacy ordinary order requests and supporting owner-scoped telemetry WebSocket. Demonstrate fixtures from both controller directions through the real routes (T01, T02, T04, T15, T20, T21).

**Plan** — [Service and gateway contracts](../../plans/iot-dispatch/03-contracts.md) · [Gateway routes and state handling](../../plans/iot-dispatch/10-gateway-and-web.md)

## Task 14 — Complete Devices, Trade and Order History using real APIs

**Repository** — `frontend-web`

**Outcome** — An owner can discover/add a battery or EV, control it manually, submit an authorized device order, observe delivery and manage an interruption using existing GridX views.

**Acceptance criteria**

- [ ] In Energy & Assets → Devices, merge registered devices, recent discoveries and readings by asset ID; keep registered devices visible without telemetry. Show Add/Confirm existing device, type, capacity, limits, last observation, SoC, plug state and actual/target power. Reuse house WebSocket, poll command status while pending and refetch on reconnect. Scope caches to user/house/asset/order and close stale control sheets after identity/house change.
- [ ] Provide Charge/Discharge/Stop for stationary batteries and Charge/Stop only for EVs. Show finite power/duration/reserve preview, estimated energy/SoC and early cutoff; disable invalid starts (including full, stale or disconnected EV), retain Stop while pending/offline. Explain grid charging, household consumption and that Stop pauses the current delivery without cancelling the trade. Show explicit Resume only for an eligible ongoing slot, Cancel for an unmatched future order.
- [ ] Replace demo order submission/availability with real APIs and preserve limit and market order choices. If no live price exists require user-entered price bound, never silently price from demo data. Default BUY to Household; for Battery/EV select enrolled matching device, refresh quote by slot/destination/device, show empty capacity, held space, power limit, available Wh, expected final SoC, plug reminder, and separate credit affordability. No reserve fields for BUY; never silently redirect to Household.
- [ ] Default SELL to Solar and label nominal rated-solar allocation; Stored battery selection shows only eligible stationary batteries, real available, held and protected Wh, reserve, household allowance and locked reserve when relevant. Refresh on slot/source/asset/reserve changes; ignore old responses. Offer Add device for empty selections and exclude EV SELL.
- [ ] Clear consent and opposite-side fields when selection changes. Require fresh quote, valid available quantity, explicit per-order authorization and disclosure that a trade can settle despite shortfall. Convert kWh in 0.1 steps exactly once to Wh and LKR to minor units; send aligned future UTC half-hour bounds while showing local time/timezone. Review device, source/destination, amount, price and applicable reserve. On changed maximum/plug/availability/slot conflict preserve draft, explain reason, refresh and require confirmation without silent fallback.
- [ ] Use actual create/list/detail/cancel and delivery endpoints; preserve keys across retries. Show order placed/filled Wh, source/destination and status independently of physical delivery and verified wallet records. Show awaiting slot/confirmation, active, paused/disconnected, measured charge or export, coverage, shortfall only if known and recovery action. Link wallet transactions if financial state is unavailable; never invent a paid status or physical success. Display stable actionable reasons and reconnect/Resume where applicable.
- [ ] Demonstrate a clean session: Add, manual start/Stop, normal BUY/Solar SELL, Battery BUY, EV BUY, stored-energy SELL, partial fill/cancel, device delivery/report, EV unplug/reconnect/Resume. Verify stale/out-of-order quote, browser closure/reload, two tabs, changed owner and idempotent timeout without demo quote or hidden database edits (T01, T04, T11, T15, T19–T22).

**Plan** — [Provisioning journey](../../plans/iot-dispatch/04-device-provisioning.md) · [Devices, Trade and History UX](../../plans/iot-dispatch/10-gateway-and-web.md) · [Delivery presentation](../../plans/iot-dispatch/09-delivery-and-settlement.md)

## Task 15 — Verify the full dispatch pipeline and rehearse safe deployment and recovery

**Lead** — Integration lead and Order, IoT, simulator, gateway, web, infrastructure and Billing QA

**Outcome** — The team can release both automatic directions and manual control together with evidence that authorization, inventory, physical bounds, replay recovery and wallet settlement remain correct.

**Acceptance criteria**

- [ ] Run the complete [release test matrix T01–T28](../../plans/iot-dispatch/11-delivery-schedule-and-tests.md) against the integrated stack. Use existing meter activation regression, approved and unauthorized owners on separate meters, a deterministic 10 kWh zero-solar battery fixture (70% SELL / 60% BUY initial SoC, 4 kW limit, 1 kW load where applicable), and a 40 kWh charge-only EV at 50%, 7.2 kW. Accelerate a shared test clock rather than only tick frequency. Feed real order-state and trade fixtures in both arrival orders through persistence and wallet calls.
- [ ] Demonstrate reservation/manual races, ordinary order regressions, fractional/zero commands, multiple and partial fills, owner transfer, user Stop, EV disconnect and explicit Resume, charge ceiling and export feedback. Trace one cross-grid battery SELL to EV BUY, one financial settlement, separate measured device/site outcomes and no extra charge on replay. Validate every expected worked quantity and verify data-loss reports remain incomplete rather than fabricating a shortfall.
- [ ] Exercise relay ACK crash, projection pre-offset-commit crash, stale/missing markers, duplicate/conflicting revisions, changed protected bounds, consumer disconnect, manual RPC outage, rebalance, restart and lost projection/retention rebuild. Prove Stop remains available, quiet healthy partitions progress, old commands cannot resume, missing baselines/overrides block unsafe execution, and no fleet reconciliation RPC or expired action occurs.
- [ ] Benchmark 1,000 and 10,000 house profiles with varied device participation, synchronized slots, many partial fills, delayed partition, restart and backlog recovery. Record active count, p95/p99 delays, pending/outbox age, ACK latency, lag, marker age, due-run delay, lock waits and missed deadlines; tune bounded concurrency/batches and stable partition sizing. Report any profile that misses the five-second evaluation target; no command may exceed its authorization deadline.
- [ ] Instrument delivery backlog, lag, marker age, telemetry age, late receipts, unconfirmed starts, expired commands, leases, reserved Wh, projected deficits, coverage gaps and wallet retries. Trace order/asset/command/trade IDs in structured logs, not high-cardinality metric labels; test alerts and record recovery runbooks.
- [ ] Rehearse additive migrations on a copy of existing PostgreSQL and SQLite, preserve old orders and registered meters, release SDKs and deploy strict simulator before the sender. Provision topic and ACLs; start IoT consumption with writes disabled, enable Order publication/backfill live commitments, verify catch-up/fresh markers, then deploy gateway and web. Enable provisioning first and prove physical path. Enable device BUY/SELL only with controller running and T01–T28 passing.
- [ ] Rehearse disabling new device orders and manual starts while maintaining Stop, reports, reservation cleanup and existing authorized delivery. For execution incident stop renewals, enqueue zero, verify local expiry and flag affected orders. Preserve commitments, audit and financial records; never roll back to an unbounded consumer with in-flight commands. Attach versions, test results, metrics and traces for SELL export, Battery BUY charge, EV interruption, Stop/restart and missing-data report before handover.

**Plan** — [Team schedule and release checklist](../../plans/iot-dispatch/11-delivery-schedule-and-tests.md) · [Baseline regressions](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Kafka recovery and scaling](../../plans/iot-dispatch/12-kafka-delivery-commitments.md) · [Settlement boundaries](../../plans/iot-dispatch/09-delivery-and-settlement.md)
