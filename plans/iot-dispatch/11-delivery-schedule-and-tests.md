---
connie-title: GridX dispatch two-week implementation and release tests
---

# 11 · Two-week implementation schedule and release tests

[Team handoff](01-scope-and-decisions.md)

**Planning assumption** — ten working days with four parallel workstreams, a working local stack and joint integration time. This is a stretch target for a small team with automatic charging and Kafka recovery included. Reuse one dispatch worker and one device enrollment flow. Validate both directions by day seven and reassess the schedule if either is missing. One developer would need more time. Use the same agreed interfaces throughout. Build from fixtures on day one and integrate continuously.

## Ownership and dependencies

| Days | A · Order | B · IoT service | C · Simulator and integration | D · Gateway and web |
|---|---|---|---|---|
| 1 | Agree selection, lock and commitment schema | Agree endpoint, receipt and projection schemas | Provision topic and permissions, capture baseline and fixtures | Agree endpoint schemas and user states |
| 2–3 | Order and delivery migrations, both quotes and replay compatibility | Discovery, provisioning, snapshot and fixture consumer | EV fixture, SQLite migration, floor, ceiling, expiry, replay and Stop | Generate clients, wire order reads and Add device |
| 4–5 | Atomic holds, releases, conflicts, manual grants and change capture | Command outbox, receipts, Stop and projection writes | Connect typed messages over existing bridge, test restart and loss | Real trade form, manual controls, both previews |
| 6–7 | Commitment relay, progress markers and dependent updates | Local scheduling, both directions, overrides and renewals | Load changes, EV unplug and charge/export tests | Submit, cancel, history, delivery and Resume |
| 8 | Test full transaction, replay and concurrency | Finish reporting and recovery | Exercise failures, rebalances and scale tests | Run complete browser flows |
| 9–10 | Joint fixes, acceptance and migration rehearsal | Joint fixes, acceptance and migration rehearsal | Record results and verify rollback | Regression, walkthrough and handover |

Assign one maintainer to publish the [protobuf contracts](03-contracts.md) and fixture bundle on day one. Use [the delivery handoff](12-kafka-delivery-commitments.md) to agree partitioning and replay behavior before splitting the producer and consumer. C can implement the pure meter integration function and tests in IoT while B owns the worker. Protect time for the actual gateway Order routes and web submission. Keep scope to the [chosen release](01-scope-and-decisions.md).

## Test environment

The owner has already tested meter activation. Keep that test as a regression. Start from the existing simulator seed, provision grid `grid01` and use a dedicated test owner with `meter-grid01-house0003` and `bat-grid01-house0003` when available. A fresh seed gave about 5.165 kWh, 50% SoC and a 4.277 kW directional limit. Inspect existing SQLite data first. Use a different owner as buyer and for authorization failures.

For repeatable tests supply a fixture house with 10 kWh capacity, 70% SoC, 4 kW discharge, 1 kW load and no solar. Use a test clock shared across slot logic and simulator ticks. Accelerate the test clock consistently. Changing only the tick timer changes the integration math. Feed valid order-state and trade fixtures in both arrival orders through the existing consumer to exercise actual persistence and wallet calls.

For charge tests set the stationary battery to 60% and provide a 40 kWh EV at 50% with a 7.2 kW charge limit. Use the simulator plug switch and the same order fixtures. Exercise a buyer and seller on different meters for the same trade.

## Release checklist

| ID | Test | Required result |
|---|---|---|
| T01 | Claim meter, wait for telemetry and heartbeat, add battery twice | One registered battery, owner-scoped, zero commands. Another user cannot list, add or control it. |
| T02 | Send +1.25, −1.25 and explicit zero through the gateway and bridge | Receipts correlate, power and SoC move correctly, Stop goes idle. Meter activation still works. |
| T03 | Delay an old start until after Stop, duplicate Stop, restart before periodic flush, cut network at expiry | No old target resumes. The simulator honors floor and expiry without the browser or backend. |
| T04 | Place normal BUY and Solar orders using the old contract | Existing idempotency, solar ledger, BUY hold and cancellation behavior remain intact. |
| T05 | Try battery SELL on the zero-solar fixture, then switch to Solar | Battery allows 1,500 Wh at 20% reserve. Solar has no capacity. No activation on order submission. |
| T06 | Book 1,500 Wh twice in different slots, race two 500 Wh requests for other slots | Exactly one more succeeds. Held inventory including allowances totals 5,000 Wh. Reordered slots preserve the bound. No new device booking while a device delivery is active. |
| T07 | Race manual discharge and reservation, or battery and ordinary orders for the same slot | No incompatible pair commits. Replaying an identical key returns its original result. A changed source conflicts. |
| T08 | Place 1,000 Wh, fill 400 then 300, cancel 300, replay events | Confirmed target 700 Wh. With 500 Wh allowance the final physical hold is 1,200 Wh until slot close. No duplicate trade, command or charge. |
| T09 | Trade before order states, states before trade, dispute one side, wallet retry | No premature dispatch. Reconciliation suspends action. A payment retry never increments target Wh. |
| T10 | With a 1 kWh commitment, step home load from 1.5 to 3 kW at 1 kW solar | The initial −2.5 kW setpoint moves toward −4 kW within authorized limits. Future protected energy survives. |
| T11 | Stop mid-slot, close browser, inject late fill, restart worker | Remains paused until explicit Resume. Never operates beyond slot end. No financial cancellation from Stop. |
| T12 | Hold net export at 1.5 kW for a complete 30-minute observation window, then test a long gap | First report shows 750 Wh and a 250 Wh shortfall on 1 kWh. Second reports incomplete evidence. Wallet totals stay unchanged. |
| T13 | Settle a cross-grid fill, retry it, then complete the BUY | Buyer, seller, grid and platform entries balance. Hold release happens once under existing rules. |
| T14 | Revoke ownership, lose commitment stream freshness or use stale readings | Starts fail, running automation stops renewing, authorized Stop stays available and old consent never transfers. |
| T15 | Drive the flow from a clean web session with real APIs | Add, manual control, sale, partial fill, delivery, history and report work without a demo quote or hidden database edit. |
| T16 | At 60% on the 10 kWh battery, reserve 2,500 Wh across other slots and race two 1,500 Wh BUY requests | Exactly one succeeds. No negative headroom. Manual charging cannot take held space. A Household BUY never starts the device. |
| T17 | Attempt a device BUY with insufficient credit, then simulate a lost commit response and retry | A failed hold leaves no new order, device hold or published message. An uncertain commit and retry cannot duplicate holds or charging. |
| T18 | Submit a 1,500 Wh BUY. Fill 600 then 400 Wh, cancel 500 Wh and replay both fills | Release 500 Wh of space. At 6,000 Wh initial energy the ceiling rises from 6,600 to 7,000 Wh. A restart cannot reset the baseline. Stop at the ceiling. |
| T19 | Buy 1 kWh into storage during solar surplus, then try to resell before and after the slot | Charge measurement follows the battery even with zero net import. Pending purchases add no sale capacity. Only fresh post-slot SoC can increase the next SELL quote. |
| T20 | Add EV, try a disconnected BUY, negative command and EV SELL, then connect and buy | Reject invalid actions at their respective boundaries. The initial 30-minute charging cap is 3,600 Wh. No discharge or export option. |
| T21 | Unplug at 750 Wh of a 1,000 Wh EV fill, restart, reconnect, leave paused | Device goes idle immediately. No automatic restart. With full observations, report 250 Wh short. Repeat with Resume and permit at most the remaining 250 Wh within the slot. No payment reversal. |
| T22 | Execute one trade between a battery seller and an EV buyer, then replay it | Each meter receives its own correct direction and one cumulative target. One financial settlement. Neither device affects the other site's measured outcome. |

## Kafka acceptance cases

| ID | Test | Required result |
|---|---|---|
| T23 | Crash after broker acknowledgement and before marking the delivery row published. Repeat after IoT writes its projection but before offset commit. | Replaying the same revision preserves one target, one run baseline and the owner's Stop. No duplicate payment. |
| T24 | Apply revisions 1, 3, 2, a duplicate 3 and a conflicting 3. | The complete revision 3 wins. Conflicting contents suspend execution and are quarantined. |
| T25 | With unchanged confirmed Wh, book then cancel a later hold for the same asset. | Earlier commitments receive updated bounds. The controller uses the latest floor or ceiling before issuing power. |
| T26 | Block one partition's relay while telemetry stays live. Repeat with a disconnected consumer and with manual RPC access disabled separately. | Stale progress stops automatic renewals for the affected partition. A healthy quiet partition keeps running. Manual RPC failure blocks new manual starts only. Stop remains available. |
| T27 | Rebalance during a slot, rebuild an empty projection, then replay expired or closed orders. | Wait for catch-up and fresh markers. Preserve local progress and overrides. Missing execution evidence blocks unsafe restarts. No expired action or fleet RPC. |
| T28 | Run the 1,000 and 10,000 house profiles in [12](12-kafka-delivery-commitments.md) with broker and database instrumentation. | Record the tested active count, p95 and p99 delays, marker age, missed deadlines and backlog recovery. No command exceeds its authorization deadline. Report any profile that cannot sustain the five-second evaluation target. |

## Deployment and fallback

1. Apply additive migrations to a copy of an existing database and verify legacy orders, registered meters and simulator targets. Release generated clients. Deploy the simulator with strict message validation before emitting commands.
2. Provision the topic and access rules. Start IoT consumption with automatic writes disabled. Enable Order publication, populate existing live commitments and verify projection catch-up and fresh markers. Deploy gateway and web. Enable provisioning first. Verify the physical command path with a test owner. Enable device BUY and SELL only with the delivery worker running and T01–T28 passing in the integration environment.
3. Monitor delivery backlog, consumer lag, marker age, stale readings, late receipts, unconfirmed starts, expired commands, active leases, held Wh, projected deficits, delivery gaps and wallet retries. Correlate order, asset, command and trade IDs in logs. Keep high-cardinality IDs out of metric labels.
4. To disable new exposure, turn off new device orders and manual starts. Keep Stop, reports, reservation cleanup and delivery for existing authorizations available. For an execution incident, stop renewals, enqueue zero, verify local expiry and flag affected orders. Preserve audit history, payment records and held commitments. Never roll back to an unbounded consumer while commands are in flight.

**Handover evidence** — record test results and versions, one trace from a sell click to measured export, a battery BUY through measured charge, an EV interruption, the same trace with Stop and a report after data loss. A registration round trip alone cannot satisfy these checks.
