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

The acceptance criteria below summarize the required outcomes. All linked plan requirements, safety invariants, worked examples and applicable T01–T28 release tests remain part of the agreed scope.

## Task 1 — Publish compatible dispatch and delivery contracts

**Repositories** — `protobuf`, `go-sdk`, `typescript-sdk`, `gridx-infra`, `docs`

**Outcome** — Order, IoT, simulator, gateway and web can implement against shared contracts and fixtures without breaking existing registration, trading or wallet clients.

**Acceptance criteria**

- [ ] Publish backward-compatible Order request, detail, availability and manual-window contracts, preserving existing tags, defaults and legacy clients while adding source, destination, asset, consent and reserve fields.
- [ ] Publish owner-scoped and internal IoT dispatch contracts for discovery, enrollment, snapshots, commands, reports and Resume; release and pin the regenerated Go and TypeScript SDKs.
- [ ] Define versioned binary delivery commitments and progress markers, with complete authorized snapshots and explicit directional limits; agree bounded signed storage commands and correlated receipts without changing meter registration or existing command routes.
- [ ] Provision the dedicated commitment topic with stable meter routing, retention and restricted producer/consumer access; capture the registration baseline and publish shared cross-language fixtures covering valid, conflicting, stale and expired cases.

**Plan** — [Scope and decisions](../../plans/iot-dispatch/01-scope-and-decisions.md) · [Baseline defects](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Contracts](../../plans/iot-dispatch/03-contracts.md) · [Kafka commitments](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 2 — Execute bounded battery and EV commands in the simulator

**Repository** — `iot-simulation`

**Outcome** — The simulator accepts valid fractional storage targets, enforces safety and deadlines locally, and reports what actually happened even when the backend or browser disconnects.

**Acceptance criteria**

- [ ] Add the deterministic charge-only EV fixture and persistent plug state without disrupting existing batteries, registration, telemetry or SQLite data.
- [ ] Validate bounded fractional and explicit-zero commands, device binding, revisions, deadlines and directional limits; persist state and correlated receipts before acknowledgement and reject invalid or stale requests.
- [ ] Apply energy only during authorized tick overlap, enforcing capacity, floors, ceilings, expiry and unplug safety. Preserve revision and SoC across restart, fail idle and never restore an interrupted target.
- [ ] Verify registration, signed/zero power, worked energy calculations, limits, duplicate/reordered commands, network loss, crash after Stop and EV unplug/reconnect through the existing bridge (T02, T03, T20).

**Plan** — [Critical simulator defects](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Simulator execution and receipts](../../plans/iot-dispatch/05-simulator-execution.md)

## Task 3 — Enroll discovered storage devices and expose trusted snapshots

**Repository** — `iot-ingestion-dispatch`

**Outcome** — An approved primary owner can explicitly add a recently observed battery or EV once; Order can quote only trusted, currently authorized devices.

**Acceptance criteria**

- [ ] Preserve meter activation and refresh discovered and registered observations monotonically, retaining device identity, capability and EV plug flags through telemetry and live reads.
- [ ] Implement owner-scoped discovery and transactional, audited enrollment of eligible batteries/EVs, requiring recent matching evidence and enforcing claim, house and identity checks; duplicate Add registers exactly once.
- [ ] Support explicit confirmation of legacy assets and current-owner authority on snapshots and renewals; suspend old bindings and runs on ownership loss without transferring consent or private history.
- [ ] Expose authenticated trusted storage snapshots and verify authorization, stale/contradictory observations, transferred claims, duplicate Add and zero commands during discovery or enrollment (T01, T14, T20).

**Plan** — [Baseline and authorization](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Storage contracts](../../plans/iot-dispatch/03-contracts.md) · [Device provisioning](../../plans/iot-dispatch/04-device-provisioning.md)

## Task 4 — Quote sellable energy and chargeable space from trusted inventory

**Repository** — `order-service`

**Outcome** — Traders receive a source-specific or destination-specific maximum before submission, based on measured storage and existing reservations rather than predicted energy.

**Acceptance criteria**

- [ ] Validate source/destination, device eligibility, consent, freshness and plug state while preserving legacy Household BUY, Solar SELL and ordinary affordability checks, including zero-solar battery eligibility.
- [ ] Add backward-compatible order selection, device reservation and meter control migrations with direction-specific holds, bounds, slot uniqueness, protected inventory and audit fields.
- [ ] Implement read-only BUY headroom and SELL export availability using the plan's conservative rounding, power/slot caps, household allowance, reserve locking and independent cross-slot budgets.
- [ ] Return current quote limits, eligibility, measurement time and stable reasons; verify worked quantities, invalid/stale snapshots, reserve limits and unchanged ordinary order behavior (T04, T05, T16, T19, T20).

**Plan** — [Order contracts](../../plans/iot-dispatch/03-contracts.md) · [Eligibility, formulas and schema](../../plans/iot-dispatch/07-order-reservations.md)

## Task 5 — Commit and release reservations atomically and grant safe manual windows

**Repository** — `order-service`

**Outcome** — Concurrent bookings, fills, cancellations, manual actions and retries cannot double-reserve energy or charging space, consume another slot's protected inventory or duplicate wallet holds.

**Acceptance criteria**

- [ ] Extend idempotency for device selections without changing legacy fingerprints; serialize order, reservation and manual mutations under meter-first locking, rechecking snapshot generation, freshness and slot conflicts.
- [ ] Atomically persist order, history, device holds, outbox and delivery changes; preserve the existing BUY credit intent and rollback/orphan recovery, with no command at placement.
- [ ] Release only unused holds on terminal outcomes, retain confirmed physical holds through slot end and reconcile conservatively; require fresh post-activity evidence and prevent late updates from reopening delivery.
- [ ] Implement bounded idempotent manual-window grants and closes under the same meter lock; verify concurrent bookings, opposing directions, manual races, partial cancellation, credit failures and uncertain commit retries (T04–T09, T13, T16–T19).

**Plan** — [Reservations and lifecycle](../../plans/iot-dispatch/07-order-reservations.md) · [Manual-window protocol](../../plans/iot-dispatch/06-manual-dispatch.md) · [Commitment capture](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 6 — Deliver manual Charge, Discharge and Stop through one durable command writer

**Repositories** — `iot-ingestion-dispatch`, `order-service`, `iot-simulation`

**Outcome** — An owner can issue a bounded manual command and observe correlated execution status; a Stop remains available even when telemetry, Order or publication is unavailable.

**Acceptance criteria**

- [ ] Validate authorized manual starts against fresh trusted telemetry, limits and duration, including EV restrictions; keep owner-authorized Stop available without telemetry, Order or publication dependencies.
- [ ] Persist fixed-deadline command intents, obtain and close manual-window grants safely, allocate monotonic revisions and atomically store immutable commands/outbox records under asset locking and idempotency.
- [ ] Publish signed bounded commands through the existing bridge, prioritize Stop and reject expired or superseded work; correlate and deduplicate receipts, expose command status and distinguish publication from execution.
- [ ] Verify duplicate requests, grant/ACK uncertainty, outages, expired commands, overlapping starts and Stop/restart behavior. Preserve slot override intent and return durable acceptance through the gateway (T02, T03, T07, T11, T14).

**Plan** — [Command protocol](../../plans/iot-dispatch/05-simulator-execution.md) · [Manual dispatch and recovery](../../plans/iot-dispatch/06-manual-dispatch.md) · [Order manual windows](../../plans/iot-dispatch/07-order-reservations.md)

## Task 7 — Publish authoritative delivery commitments and source progress

**Repositories** — `order-service`, `gridx-infra`

**Outcome** — Every change to a device order's confirmed target, authorization or protected limits reaches IoT reliably, without coupling physical execution to financial settlement or polling the Order fleet.

**Acceptance criteria**

- [ ] Capture affected device orders transactionally on trade, state, reservation and expiry changes, including counterpart orders and earlier dependent bounds; retain generation and pending-work age.
- [ ] Recompute authoritative cumulative targets from consistent confirmed trade evidence, independent of wallet completion; publish complete versioned states and protected bounds, suspending conflicts and never reactivating closed orders.
- [ ] Persist immutable delivery outbox snapshots atomically, publish in per-order revision order with stable meter keys and retry safely after broker acknowledgement without blocking ordinary order publication.
- [ ] Publish partition progress only after earlier committed work is acknowledged; verify arrival skew, cumulative fills, changed protection, cross-meter targets, replay and stalled-partition isolation (T08, T09, T22–T26).

**Plan** — [Order-to-IoT contract](../../plans/iot-dispatch/03-contracts.md) · [Reservation impacts](../../plans/iot-dispatch/07-order-reservations.md) · [Transactional commitments, outbox and progress](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 8 — Project commitments locally with replay and partition-health fencing

**Repository** — `iot-ingestion-dispatch`

**Outcome** — IoT can evaluate each due meter from a durable local view, with current authorization established by Kafka progress rather than fleet-wide RPCs.

**Acceptance criteria**

- [ ] Operate a dedicated binary commitment consumer and durable local projection with due indexes, separate execution history and validation of identity, revisions, authorization and bounds.
- [ ] Apply newer complete snapshots and quarantine conflicts; atomically persist projection, run wake-up and contiguous progress before offset acknowledgement, fencing pending starts and stopping only the affected run on suspension or closure.
- [ ] Gate starts and renewals on catch-up, fresh source-time partition markers and current lease/revision; stop on stale progress without affecting healthy partitions or telemetry.
- [ ] Verify duplicates, reordering, crash-before-offset-commit, stale markers, rebalance and lost-projection/retention rebuild, preserving baselines and overrides without replay-triggered action or fleet RPC fallback (T23–T27).

**Plan** — [Kafka projection, progress and recovery](../../plans/iot-dispatch/12-kafka-delivery-commitments.md) · [Automatic dispatch scheduling](../../plans/iot-dispatch/08-automatic-dispatch.md)

## Task 9 — Schedule bounded automatic delivery and preserve owner overrides

**Repository** — `iot-ingestion-dispatch`

**Outcome** — Only a confirmed, currently authorized device order can drive one controller per meter and slot, including when the browser is closed; Stop wins over later fills, retries and restarts.

**Acceptance criteria**

- [ ] Maintain one durable authorized run per meter/slot/order with baseline, target, measurement progress and lease; evaluate due READY commitments locally and only during the valid slot with fresh telemetry.
- [ ] Fence writes and publication against current ownership, lease, commitment revision and override; renew bounded setpoints using the plan's deadband, lifetime and freshness deadlines.
- [ ] Persist owner Stop overrides atomically with zero intent, including before the first fill; distinguish EV interruption and ordinary controller zero, and require explicit authorized Resume for paused runs.
- [ ] Verify late fills, multiple workers, stale state, owner loss, page closure, restart and Resume. Preserve original baseline, pause on missing evidence and finalize without commands beyond slot expiry (T08, T11, T14, T23, T26, T27).

**Plan** — [Local scheduling, leases and overrides](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Command writer](../../plans/iot-dispatch/06-manual-dispatch.md) · [Kafka freshness fencing](../../plans/iot-dispatch/12-kafka-delivery-commitments.md)

## Task 10 — Charge a selected battery or EV for the confirmed BUY quantity

**Repositories** — `iot-ingestion-dispatch`, `iot-simulation`

**Outcome** — A matched authorized device purchase increases that device's stored energy up to the confirmed Wh and protected charging ceiling, regardless of household net import.

**Acceptance criteria**

- [ ] Capture the selected device's initial stored Wh once from fresh idle evidence after confirmation, preserving the baseline across later fills, pauses and restarts.
- [ ] Compute positive bounded charge targets from cumulative confirmed Wh, protected ceiling, device limits and remaining time; stop at the ceiling/full/slot end and flag infeasible targets.
- [ ] Enforce fresh EV connection at every renewal, persist an unplug pause and require explicit Resume without changing the original baseline or allowing EV discharge/SELL.
- [ ] Verify worked partial-fill targets, replay, solar surplus, later SELL eligibility and EV unplug/replug/Resume, protecting other reservations and preserving wallet/Household behavior (T16–T22).

**Plan** — [Charging reservation](../../plans/iot-dispatch/07-order-reservations.md) · [BUY controller and EV disconnect](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Simulator limits](../../plans/iot-dispatch/05-simulator-execution.md)

## Task 11 — Discharge a selected stationary battery to support confirmed site export

**Repositories** — `iot-ingestion-dispatch`, `iot-simulation`

**Outcome** — A confirmed stored-energy sale controls net site export with feedback, while respecting reserve, household allowance, protected later holds and physical power limits.

**Acceptance criteria**

- [ ] Calculate remaining confirmed export from eligible measured net export and time remaining, never assuming missing evidence is zero or equating battery discharge with site export.
- [ ] Compute feedback from measured net and signed battery power; bound discharge by device/site limits, owner and protected floors, household allowance, remaining energy and command deadline.
- [ ] Use zero when solar suffices or the target is met; disclose shortfall risk, preserve future reservations and pause safely on inconsistent identity, missing coverage or expired authorization.
- [ ] Verify stable worked setpoints, load changes, late fills, power caps, zero-solar operation, changed protection, missing evidence and Stop/restart without over-discharge (T05, T08–T12, T14, T22, T25).

**Plan** — [SELL budgeting and protected inventory](../../plans/iot-dispatch/07-order-reservations.md) · [Export feedback and bounded setpoints](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Delivery measurement](../../plans/iot-dispatch/09-delivery-and-settlement.md)

## Task 12 — Report verified physical delivery separately from financial settlement

**Repositories** — `iot-ingestion-dispatch`, `order-service`, `billing-wallet-service`

**Outcome** — Owners can see device charging or site export, shortfalls and evidence quality without changing per-fill monetary settlement or claiming energy provenance.

**Acceptance criteria**

- [ ] Implement the reusable deduplicated export integration primitive, bounded to eligible in-slot observations, tracking fractional energy, missing coverage and late evidence without retroactive actuation.
- [ ] Measure BUY device energy increase using the durable baseline and eligible final same-device reading; persist raw and attributed delivery, coverage, state, risk and interruption reasons for both directions.
- [ ] Expose owner-scoped reports with confirmed quantity, measured delivery and shortfall only when evidence is complete; preserve closed revisions and distinguish ordinary orders, wallet settlement and physical delivery.
- [ ] Verify measured charge/export and missing-data cases, EV interruption, replay and unchanged per-fill Billing amounts, credit release and trade-ID retries; no financial adjustment or new settlement path (T09, T12, T13, T18, T19, T21, T22).

**Plan** — [Physical delivery and settlement](../../plans/iot-dispatch/09-delivery-and-settlement.md) · [Measurement and controller](../../plans/iot-dispatch/08-automatic-dispatch.md) · [Reservation release](../../plans/iot-dispatch/07-order-reservations.md)

## Task 13 — Expose authenticated storage, order and delivery routes through the gateway

**Repository** — `api-gateway`

**Outcome** — The browser can use real, typed device and trading APIs with consistent authorization, idempotency and failure semantics. Coordinate with [gateway US-4.1 and US-7.3](../api_gateway/stories.md) and [Order US-10.1](../order_service/stories.md) so overlapping work is tracked once.

**Acceptance criteria**

- [ ] Wire authenticated typed Order and IoT clients with validated configuration, timeouts and rate limits; derive identity from the principal and keep internal RPCs and device-control internals private.
- [ ] Expose owner-scoped discovery, provisioning and create/list/get command routes under the existing IoT asset API, returning durable acceptance and retaining idempotency keys.
- [ ] Expose order availability, creation, listing, detail, cancellation, delivery and Resume routes with fixed paths first, reading IoT reports rather than consuming commitments.
- [ ] Validate UTC slots, typed direction-specific fields and safe integer conversions; preserve actionable error semantics, offline Stop and retry behavior, and verify cross-user access, spoofing, legacy requests and both controller directions (T01, T02, T04, T15, T20, T21).

**Plan** — [Service and gateway contracts](../../plans/iot-dispatch/03-contracts.md) · [Gateway routes and state handling](../../plans/iot-dispatch/10-gateway-and-web.md)

## Task 14 — Complete Devices, Trade and Order History using real APIs

**Repository** — `frontend-web`

**Outcome** — An owner can discover/add a battery or EV, control it manually, submit an authorized device order, observe delivery and manage an interruption using existing GridX views.

**Acceptance criteria**

- [ ] Complete Devices using real discovery/enrollment and telemetry APIs, showing registered/offline assets, EV plug state and actual/target power with identity-scoped caches and reconnect recovery.
- [ ] Provide bounded Charge/Discharge/Stop controls with previews, eligibility and status, EV charge-only behavior, offline Stop and explicit Resume; explain grid/household effects and trade-independent interruption.
- [ ] Replace demo submission with real Household/Battery/EV BUY and Solar/Battery SELL quotes, preserving order types, price bounds, affordability, per-order consent, safe units and UTC slots; refresh conflicts without silent fallback.
- [ ] Use real order history, cancellation, delivery and wallet evidence; demonstrate all device and ordinary order flows, partial fills, reconnect/Resume, stale quotes, identity changes and repeat/timeout safety (T01, T04, T11, T15, T19–T22).

**Plan** — [Provisioning journey](../../plans/iot-dispatch/04-device-provisioning.md) · [Devices, Trade and History UX](../../plans/iot-dispatch/10-gateway-and-web.md) · [Delivery presentation](../../plans/iot-dispatch/09-delivery-and-settlement.md)

## Task 15 — Verify the full dispatch pipeline and rehearse safe deployment and recovery

**Lead** — Integration lead and Order, IoT, simulator, gateway, web, infrastructure and Billing QA

**Outcome** — The team can release both automatic directions and manual control together with evidence that authorization, inventory, physical bounds, replay recovery and wallet settlement remain correct.

**Acceptance criteria**

- [ ] Run the full T01–T28 integration matrix with deterministic battery/EV fixtures, approved and unauthorized owners, consistent test clock and order/trade arrival permutations; verify both automatic directions, manual control and unchanged settlement.
- [ ] Rehearse relay/projection crashes, stale markers, conflicting revisions, outages, rebalances, restarts and retention rebuild; prove overrides, bounds, Stop and local expiry remain safe without duplicate payment or fleet polling.
- [ ] Benchmark the plan's 1,000/10,000-house profiles, record delay, lag, age, locks, deadlines and recovery results; instrument operational signals, test alerts and preserve correlated structured traces without high-cardinality metric labels.
- [ ] Rehearse additive upgrades, staged rollout and safe fallback with existing data preserved, explicit enablement gates and retention of commitments, audit and financial records; attach release versions, tests, metrics, traces and runbooks before handover.

**Plan** — [Team schedule and release checklist](../../plans/iot-dispatch/11-delivery-schedule-and-tests.md) · [Baseline regressions](../../plans/iot-dispatch/02-baseline-and-defects.md) · [Kafka recovery and scaling](../../plans/iot-dispatch/12-kafka-delivery-commitments.md) · [Settlement boundaries](../../plans/iot-dispatch/09-delivery-and-settlement.md)
