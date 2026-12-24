---
connie-title: GridX physical delivery reports and financial settlement
---

# 09 · Report delivery without changing wallet settlement

[Team handoff](01-scope-and-decisions.md) · [Controller](08-automatic-dispatch.md)

**Affects** — IoT reporting, Order read model and web. Keep Billing's existing financial behavior. No new ledger operation, reservation extension, payment reversal or penalty is in this scope.

## Decision and limits

Treat the product as a simulated market with financial settlement at confirmed fill and separately measured device charging or site export. A device order reserves capacity, a fill triggers action, and the app reports the observed outcome. Financial success cannot serve as proof of physical delivery.

A seller can still be paid and a buyer can still be charged money despite device failure, EV disconnection or a deliberate Stop. Disclose this limitation before authorization and in the report. Retain failures for review. This release cannot promise financially enforced physical delivery or verified energy provenance. A real-money delivery guarantee would require separate shortfall, dispute and adjustment rules. Reversing money from one missing telemetry sample would create a new failure mode.

The [Kafka commitment](12-kafka-delivery-commitments.md) authorizes a physical target after fill confirmation. Its revision is independent of settlement state. Replaying commitments must not call Billing, restart the observation interval or reset the measured amount. Retain final commitment quantities for reports even after slot closure.

## Preserve existing behavior

| Stage | Current responsibility |
|---|---|
| Order creation | Order reserves BUY credits before its creation transaction commits. SELL uses the applicable energy allocation. |
| Executed trade | Order records a unique trade, validates both orders, grid and price limits, then waits for both sides' cumulative quantity confirmation and reconciliation checks. |
| Settlement | The existing worker calls Billing per fill and retries by trade ID. The wallet can settle before the delivery slot starts. |
| Release | A terminal BUY releases unused credit after expected fills have settled and no pending trades remain. Device holds follow the [physical reservation lifecycle](07-order-reservations.md) independently. |

Keep energy price and grid fee separate. For a 400 Wh cross-grid fill at 4,600 minor units/kWh with a 400 grid rate, the gross seller energy amount is LKR 18.40. The grid amount is LKR 1.60. The buyer owes LKR 20 before the buyer platform fee. Calculate platform fees on energy as today. Use Billing's actual results for wallet figures. See [grid fee rules](../billing-wallet-service/10-billing-grid-fee-integration.md).

## BUY measurement

For a Battery or EV BUY use the selected device's stored energy increase in the ideal simulator. Read the [durable starting value](08-automatic-dispatch.md) and final SoC from the same asset. Compute the nonnegative difference in Wh with the same capacity and integer rounding at both ends. Attribute at most the cumulative confirmed Wh. Keep raw and attributed values, connection state, time coverage and any interruption reason. A valid terminal idle sample after the last command and before any other run can close the measurement. A ceiling reached early on a partial fill is provisional until the slot closes.

A 1,000 Wh confirmed BUY starting at 6,000 Wh and ending at 6,750 Wh reports 750 Wh added and 250 Wh short. If the final sample, original baseline or identity is missing, or activity cannot be isolated, mark the result incomplete and withhold the numerical shortfall. Never substitute household import for device charge. Show grid import separately, since local solar can supply part of the charge. No claim of tracing a purchased unit to the device is implied.

## SELL measurement

1. IoT maintains a report for the exclusive battery SELL and slot. Start the observation window at the first confirmed active run, no earlier than slot start. Record any delay separately. End at slot end. If no confirmation is observed during the slot, show no verified delivery evidence for a late confirmed sale. No retroactive command.
2. Integrate positive site export over time using `max(0, net_kw) × seconds / 3.6` Wh. Order samples by meter and measurement time. Deduplicate by the persisted reading identity. Use only time inside the observation window. For a live estimate integrate through the latest reading timestamp. Calculate controller time remaining from this same cutoff, then bound command expiry using server time. At finalization count the last sample only up to the earlier of slot end or ten seconds after measurement. Recompute the final report from stored readings to include late data.
3. Follow the existing energy reader's bounded interval approach. At the five-second cadence count up to ten seconds per sample for this report. Record any excess gap and missing leading or trailing time. This is stricter than the general dashboard's 30-second cap. Treat missing evidence as incomplete, never as a measured zero. A fresh zero reading is real evidence.
4. Keep fractional Wh until display. Persist confirmed Wh, raw export, covered seconds, unknown seconds, measured contribution capped at confirmed Wh, risk and last update. Compute `shortfall_wh = max(0, confirmed_wh - measured_export_wh)` only with complete coverage. Count the same site export once for the entire order, even with several fills. Never add battery discharge Wh to net export.
5. Preserve override, interruption and reserve-limit reasons even if later solar covers the sale. Allow late readings to revise the report, with an audit timestamp. The worker never writes to a wallet. For ordinary Solar orders show the existing market status and site readings without inventing a per-order delivery result.

## What the owner sees

| Market | Wallet | Delivery |
|---|---|---|
| 1,000 Wh bought | Settled | EV disconnected, 750 Wh added, 250 Wh short at slot close |
| 1,000 Wh bought | Pending | Battery charging, 420 Wh added so far |
| 1,000 Wh matched | Settled | Awaiting slot |
| 1,000 Wh matched | Pending | 420 Wh exported so far |
| 1,000 Wh matched | Settled | 750 Wh measured, 250 Wh short, 75% covered by export |
| 1,000 Wh matched | Settled | Incomplete readings, final shortfall unknown |

The partial export example assumes complete observation time. A 1.5 kW net export for 30 minutes equals 750 Wh. The 250 Wh difference produces no automatic adjustment. Only display settlement when confirmed by a financial record. If a per-order financial status is unavailable, link to wallet transactions and omit the badge.

**Done when** a replayed fill, a failed battery, missing readings and a user Stop leave the existing per-fill totals unchanged. Test that a wallet retry also leaves the physical target unchanged.
