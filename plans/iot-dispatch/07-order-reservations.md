---
connie-title: GridX Order Service storage capacity and reservations
---

# 07 · Sellable energy, charging space and cross-slot reservations

[Team handoff](01-scope-and-decisions.md) · [Contracts](03-contracts.md) · [Automatic dispatch](08-automatic-dispatch.md)

**Affects** — Order domain, IoT client, PostgreSQL, order creation, cancellation, reconciliation and query responses. This is the authoritative inventory calculation. The gateway and web display its result. IoT supplies observations and enforces the protected floor or ceiling.

## 1. Resolve the destination or source first

Resolve trading permission and the single approved house, meter and grid as today. Then branch in Order's participant resolution.

| Request | Eligibility and allocation |
|---|---|
| Household BUY | Default for existing clients. Keep wallet and participant checks. No device hold or command. |
| Battery or EV BUY | Keep the BUY credit hold. Also require consent, the correct registered asset type, an online meter, an idle device with a fresh snapshot and positive charge limit. An EV must explicitly report plugged in. Require no solar rating. Reserve charging space. |
| Solar SELL | Retain the online meter, 60-second reading check and positive rated solar. Keep `floor(rated_solar_kw × 1000 × 0.5)` Wh less existing solar allocations. This is a nominal cap, even at night. Display it as such. Do not promise that the seller will generate that amount. |
| Battery SELL | No rated solar requirement. Require per-order consent, registered BESS, valid capability and matching fresh telemetry from `GetStorageSnapshot`. Require an idle battery for booking. Apply the calculation below. Never add the solar cap to this value. |

Keep the default Solar path for existing callers. Include side, normalized source or destination, asset, consent and applicable reserve in device request fingerprints. Preserve the original fingerprint format for ordinary Solar and Household retries. Check an existing idempotency key before new capacity checks. The same key cannot switch destination, asset or source.

## 2. Quote a targeted BUY

Use the same 15-second device freshness check as manual start. Work in integer Wh, rounding available capacity down. Compute stored energy from the unrounded trusted capacity and SoC before rounding up for the headroom test. Do this per asset, across all live slots. Reject a battery request pointing at an EV or vice versa.

```text
capacity_wh        = floor(capacity_kwh × 1000)
occupied_wh        = ceil(capacity_kwh × 1000 × soc_pct / 100)
headroom_wh        = max(0, capacity_wh - occupied_wh)
reserved_charge_wh = sum(live BUY holds for this asset in all slots)
free_charge_wh     = max(0, headroom_wh - reserved_charge_wh)
slot_limit_wh      = floor(max_charge_kw × 1000 × 0.5)
available_wh       = floor(min(free_charge_wh, slot_limit_wh, 20000) / 100) × 100
```

Hold exactly the requested charge Wh. There is no household allowance for BUY because the goal is energy added to the selected device. Available cash remains a separate constraint. An unplugged EV, a missing plug flag or a quote below 100 Wh disables submission.

**Example.** A 10 kWh battery at 60% has 4,000 Wh of empty space. A 4 kW charge limit allows 2,000 Wh in 30 minutes. If other slots already hold 2,500 Wh, only 1,500 Wh is available. A later cancellation of 500 unfilled Wh restores the full 2,000 Wh slot limit.

**Keep the two budgets independent.** A pending BUY never increases sellable energy. A future SELL never creates extra empty space for a BUY. This permits both directions in separate slots without relying on a forecast. Only fresh post-slot telemetry makes completed charging available to subsequent sell orders. An EV never contributes sellable energy.

## 3. Quote a battery SELL

The current simulator supplies all necessary physical inputs. It models no conversion losses. Use fixed-point units and conservative rounding. Read capacity and SoC from the same trusted snapshot, check consistency with the registered limits and reject invalid or incomplete values. Resolve the effective floor across all live bookings for the meter's battery. For this scope only one registered battery per meter can have live holds at a time. The first live battery SELL fixes its reserve percentage. Later SELL bookings must use that percentage until all export holds end. Separate EV BUY holds are allowed. Show the locked value in the form.

```text
capacity_wh   = floor(capacity_kwh × 1000)
stored_wh     = floor(capacity_wh × soc_pct / 100)
floor_wh      = ceil(capacity_wh × reserve_bps / 10000)
usable_wh     = max(0, stored_wh - floor_wh)
held_wh       = sum(live SELL holds plus allowances on this battery across all slots)
free_wh       = max(0, usable_wh - held_wh)

power_wh      = floor(max_discharge_kw × 1000 × 0.5)
allowance_wh  = ceil(max(0.5, consumption_kw) × 1000 × 0.5)
slot_limit_wh = max(0, power_wh - allowance_wh)
energy_limit  = max(0, free_wh - allowance_wh)
available_wh  = floor(min(slot_limit_wh, energy_limit, 20000) / 100) × 100
```

The **household allowance** budgets battery energy for home consumption before export. Use the latest load with a proposed configurable 0.5 kW minimum, and assume zero future solar for this calculation. This is a simple estimate. Higher actual demand, delayed fills or a reserve constraint can still cause a shortfall. Do not credit expected generation, purchases, charging schedules or future unfilled orders. Refuse missing or negative consumption. Recompute at submission and return the updated maximum on a conflict.

For an accepted battery SELL hold **requested export Wh plus one household allowance**. Store the allowance exactly once per order. It protects inventory and does not increase the quantity offered, traded or billed. Round the export down to the order step, never the safety floor. A quote below 100 Wh disables submission.

### Worked case

A 10 kWh battery at 70% with a 20% reserve has 5,000 usable Wh. A 4 kW discharge limit gives 2,000 Wh per half hour. With 1 kW home load the allowance is 500 Wh. At most 1,500 Wh can be offered for one slot.

| New slot | Export requested | Total held after acceptance | Free above reserve |
|---|---:|---:|---:|
| 18:00 | 1,500 Wh | 2,000 Wh | 3,000 Wh |
| 18:30 | 1,500 Wh | 4,000 Wh | 1,000 Wh |
| 19:00 | 500 Wh | 5,000 Wh | 0 Wh |

A 600 Wh request for the third slot must fail. Placing the slots in reverse chronological order cannot increase inventory. A 2 kW limit with the same load would cap any single sale at 500 Wh.

## 4. Migrate without disturbing ordinary orders

- Add nullable order selection metadata. Persist asset, type, consent timestamp, applicable reserve and normalized source or destination. Expose them in detail and history. Interpret existing SELL rows as Solar and existing BUY rows as Household.
- Keep `energy_slot_capacity` and `energy_allocations` for Solar. Use a single device reservation table keyed by order ID. Store meter, asset, UTC window, direction (`CHARGE` or `EXPORT`), requested Wh, held Wh, allowance, reserve, verified capacity, snapshot time, state and release reason. Require held Wh within 0…requested and zero allowance on charge. Sum in separate directions, with the allowance added once to each live export hold. Index by asset, direction and active window. Enforce one live device reservation per meter and slot with a partial unique index.
- Add one meter control row for serialization, current manual window and last activity cutoff. Create on demand and lock with `SELECT FOR UPDATE`. Use the same lock for every order when checking slot exclusivity, for releasing device holds, and for manual window grants. Do not rely solely on a unique index across device rows to exclude Solar or BUY races.
- Slot conflicts include pending, open, partially filled, cancel-pending, filled and any terminal order with filled quantity. A cancelled or rejected order with zero filled Wh frees the slot after terminal processing. A device order excludes other orders in its slot. Ordinary orders remain compatible with each other.

## 5. Commit atomically

1. Get the fresh snapshot outside the write transaction. Preview never locks inventory. On create also capture the current meter generation before requesting the snapshot. Increment it on every relevant change. A changed generation requires a fresh snapshot and bounded retry.
2. Begin the existing creation transaction. Lock the meter row, recheck the slot is still future, idempotency, conflicts, generation, manual window, measurement age and activity cutoff. Re-read all live holds under lock. Lock in a consistent order across mutations. Avoid taking locks on existing order rows while holding the meter lock if another path locks orders first. Use a consistent meter-first path for device mutations. For an incoming update that starts with an order ID, read the immutable meter and direction without a row lock, acquire the meter lock, then lock and revalidate the order. Keep financial workers independent of the meter lock.
3. Reject new device bookings for a meter while a device slot is in progress. This avoids subtracting both the full active hold and energy already reflected in live SoC. After slot end require a fresh idle reading measured after that boundary. A pending manual window also prevents booking.
4. Repeat the calculation with the locked inventory. Insert order, device detail, reservation, initial history and existing order outbox record in one transaction. Branch around the existing solar allocator for device orders. Roll everything back on failure. For a device order, also record the durable [delivery change](12-kafka-delivery-commitments.md) in the transaction. No device command at placement.
5. Keep the existing BUY reservation intent, bounded `ReserveCredits` call, commit and orphan cleanup. In the same order transaction, reserve device space before calling Billing. A failed credit hold rolls back the device hold, order and unpublished outbox entry. If the remote hold succeeds but local commit fails, let the existing intent recovery handle the wallet. Retry under the original order ID. Limit the extra serialization to the affected meter. Test the existing bounded wallet call under contention. Never hold a cross-service lock while waiting for a device.

## 6. Release exactly once

| Order event | Device reservation treatment |
|---|---|
| Pending, open, partial fill or cancel requested | Keep the full order hold while further fills are possible. Only confirmed Wh can drive a command. |
| Terminal rejection or cancellation with zero fills | Release charge space or export plus allowance in the order update transaction. |
| Terminal partial cancellation or expiry | Set held Wh to original minus unfilled Wh in the corresponding direction. For export only, keep one allowance if any fill remains. Release only the unused difference. |
| Fully filled | Keep the hold through delivery. A terminal financial state does not free energy. |
| Slot end | Expire commands. Close the reservation once by UTC deadline. Preserve history and require a fresh post-slot snapshot before reuse. A late update may correct reporting but never reopen expired dispatch. |
| Reconciliation or invalid evidence | Suspend action. Preserve the conservative hold until reconciled or slot end. |

Update device holds in the same transaction as the terminal order state **before the current terminal BUY early return** in `persistEngineUpdate`. Preserve scheduling of wallet release. For battery SELL bypass the solar-only release routine. A terminal update may arrive before trade records. Keep the filled amount reserved while confirmation catches up. A worker closes due rows even after restart. Reconcile held amounts against order state and flag drift. A drop in measured energy or loss of available charging space can leave existing commitments at risk. Set new availability to zero and protect future holds in the controller. Never create a negative balance or silently cancel a fill.

Record affected delivery work on both trade and order-state changes. Include reservations whose protected floor or ceiling changes when a later slot is booked or released. A terminal order with a confirmed fill stays eligible until its slot ends. Kafka publication runs outside financial and reservation transactions.

**Done when** the numerical tests, concurrent booking and manual races, cancellation replay, battery-only fixture and ordinary BUY/Solar regression tests in [11](11-delivery-schedule-and-tests.md) pass.
