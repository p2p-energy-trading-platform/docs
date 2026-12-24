---
connie-title: GridX automatic dispatch for confirmed device orders
---

# 08 · Automatic charging and discharge

[Team handoff](01-scope-and-decisions.md) · [Reservations](07-order-reservations.md) · [Delivery evidence](09-delivery-and-settlement.md)

**Affects** — Order's Kafka publisher, IoT commitment consumer, local delivery worker, command writer and PostgreSQL. One small controller serves each active meter. The user chooses the order, price, device and direction. A BUY charges the selected battery or EV. A SELL discharges a stationary battery to meet site export. The worker never places or changes an order. Ordinary Household and Solar orders never enter this worker.

## Why a SELL needs export feedback

A 1 kWh sale over 30 minutes needs 2 kW average **net export**. The grid sees what remains after household use. Sending a fixed 2 kW discharge can leave a deficit. A feedback loop means reading the meter again and correcting the battery target.

| Condition | Solar | Home | Battery discharge | Net export |
|---|---:|---:|---:|---:|
| Fixed 2 kW command | 1 kW | 1.5 kW | 2 kW | 1.5 kW |
| Corrected command | 1 kW | 1.5 kW | 2.5 kW | 2 kW |
| Appliance turns on | 1 kW | 3 kW | 2.5 kW | 0.5 kW |
| Corrected again, if allowed | 1 kW | 3 kW | 4 kW | 2 kW |

A later correction may need more than 4 kW to catch up. If capped at 3 kW, the last row could export only 1 kW. Report the gap. If solar alone covers the target, command zero and save stored energy. “Stored battery” authorizes the use of storage to support the site's export. A single meter cannot certify the origin of every exported Wh.

## 1. Read due commitments from IoT storage

The [Kafka consumer](12-kafka-delivery-commitments.md) applies cumulative commitments to IoT PostgreSQL. Every five seconds, claim due rows locally in bounded batches, using an index on state and next evaluation time. Include outstanding runs that need a Stop. Wake a run immediately on a changed target, suspension or closure. Only a READY row with current authorization, a healthy stream and positive confirmed Wh can run in the half-open UTC interval `[slot_start, slot_end)`. A future row waits until the clock reaches its slot and the partition has processed a progress marker checked at or after slot start. This includes protection changes made just before the booking cutoff.

Use the projected protected floor for a SELL or ceiling for a BUY. Reject inconsistent capacity or missing limits. The controller never sums repeated messages. For fills of 400 Wh then 300 Wh, the snapshots carry 400 then 700 Wh. A cancelled unfilled remainder preserves 700 Wh. The feedback calculation still uses fresh local telemetry on each evaluation, even if there are no further fills.

## 2. IoT schedules and owns the run

Maintain one durable run per meter and slot, keyed to the order. Store authorization identity, asset, direction, initial stored Wh at first confirmed activity, target, measured charge or integrated export, measurement cursor, lease, override, last command, risk and reason. Acquire a bounded worker lease with a generation check. Before enqueueing, lock the asset then the run and verify the current lease, owner, consent, slot, override, command revision and observation freshness. Lock and compare the projected commitment revision as part of this transaction. Attach its order ID and revision to each automatic outbox intent. Recheck before publishing a nonzero target. Discard superseded work and recompute on the latest revision.

For a waiting row, persist the order identity and any owner override but never send a start. Start only with confirmed Wh and a fresh in-slot reading. If confirmation arrives late, use time left. Count only eligible interval samples from [09](09-delivery-and-settlement.md). Persist the first activation and never restart the measurement window on additional fills. Do not catch up by running after slot end.

## 3. BUY · Charge the selected device

Use the same worker for stationary batteries and EVs. Require fresh asset identity, idle initial state, valid charge limit, authorization and for EVs `plugged_in=true`. Capture the initial stored energy once after confirmation and before the first command. Keep the original baseline across additional fills, retries, pauses and restarts. A confirmed BUY of 1 kWh requests a 1 kWh **increase at the device**. Household load and solar can change net grid import independently.

```text
initial_wh        = floor(initial_capacity_kwh × 1000 × initial_soc_pct / 100)
current_wh        = current_capacity_kwh × 1000 × current_soc_pct / 100
max_stored_wh     = min(initial_wh + confirmed_wh, protected_ceiling_wh)
remaining_wh      = max(0, max_stored_wh - current_wh)
target_charge_kw  = remaining_wh × 3.6 / remaining_seconds
power_kw          = min(device_max_charge_kw, target_charge_kw)
```

Guard against zero or negative time before division. Send a positive command with this absolute ceiling and zero floor, using the expiry rule in section 5. Use the last trusted sample time for the energy calculation and server time for expiry. The simulator enforces the ceiling locally on every tick. Stop when the ceiling is reached, the device is full or time runs out. Mark any unachievable balance as at risk. A new confirmed fill may raise the ceiling, subject to the same protected space. Never extend the slot.

**Partial fill.** A battery starts at 6,000 Wh. The first 600 Wh fill permits charging only up to 6,600 Wh. A subsequent 400 Wh fill raises the ceiling to 7,000 Wh. At 6,300 Wh with 900 seconds left the worker requests +2.8 kW for the remaining 700 Wh. A duplicate fill cannot increase the target again.

**EV disconnect.** Check plug state again on every renewal. If it is missing or false at slot start or during execution, request zero for any running charge and persist a pause. Treat a disconnect receipt the same way, including across worker restarts. Do not resume on reconnect alone. Require explicit Resume with fresh connected telemetry and time remaining. Continue from the original baseline. If disconnected before any command was authorized, capture the first baseline on Resume. Never redirect the purchase to a different device, force a discharge or place a replacement order.

## 4. SELL · Compute a bounded discharge setpoint

Use one consistent meter sample. Positive battery power means charging. Negative means discharging. Export is positive. Let `window_s` be the time until the earliest expiry in section 5. Stop before division if either time is nonpositive.

```text
remaining_wh     = max(0, confirmed_wh - measured_export_wh)
target_export_kw = remaining_wh × 3.6 / remaining_seconds
baseline_kw      = net_kw + measured_battery_power_kw
needed_kw        = max(0, target_export_kw - baseline_kw)

run_floor_wh     = initial_stored_wh - confirmed_wh - household_allowance_wh
min_stored_wh    = max(0, protected_wh, run_floor_wh)
free_wh          = max(0, stored_wh - min_stored_wh)
energy_limit_kw  = free_wh × 3.6 / window_s
discharge_kw     = min(needed_kw, device_max_discharge_kw, energy_limit_kw)
power_kw         = -discharge_kw
```

**First check remaining energy.** At zero remaining Wh, stop even if the house is importing. Never exceed the protected floor to chase the target. Cap any configured site export limit and disclose an infeasible target. Recompute the floor using verified current capacity and owner reserve. Suspend on a changed asset identity or inconsistent capacity. If the battery reaches the floor, let solar continue contributing and show shortfall risk.

Adding measured battery power back to net removes its existing effect. For measured export +2 kW at battery power −2.5 kW the baseline is −0.5 kW. With the same 2 kW target the next discharge stays 2.5 kW. Using the previous requested power instead of the measured value would be wrong after a clamp or failed command.

## 5. Avoid command churn and recover safely

- Act on fresh readings using the existing command writer. Start with a 0.1 kW deadband and 15-second maximum command lifetime. Refresh when five seconds remain even if unchanged. Expire automatic commands at the earliest of issue time plus 15 seconds, slot end and the [partition freshness deadline](12-kafka-delivery-commitments.md). Never extend a deadline with a retry. Changes to the floor, ceiling, Stop and safety limits bypass the deadband. Do not send repeated idle commands while already idle.
- On stale telemetry, stale Kafka progress, a missing or suspended local commitment, ownership change or uncertain execution, stop renewing and issue a higher-revision zero for any running target. The local deadline bounds an outage. Record an interruption. Resume only when current evidence is trustworthy and remaining time is positive.
- A user Stop always wins. Persist a slot override in the same transaction as the Stop intent, including a Stop while waiting for the first fill. Key it by owner, meter, asset and the current UTC half-hour even if no worker row exists yet. Read it under the same asset lock on every automatic write. A manual Stop outside a device slot never suppresses the next slot. Block all later renewals and late fills from restarting it. Distinguish a user Stop or EV disconnect from a controller zero caused by abundant solar or a completed partial charge. Only explicit Resume clears the user override after a fresh check.
- On worker restart, load existing runs, overrides and readings, reclaim expired leases and recompute after Kafka catch-up from the latest local commitments and readings. For BUY, use fresh absolute SoC and the durable baseline before resuming. If the baseline is unavailable, suspend. For SELL, when sample coverage is incomplete do not assume zero export and discharge extra to compensate. Pause automatic catch-up until evidence is restored. End at the slot boundary and finalize the report.

**Done when** a BUY stops at the confirmed target despite replay, an EV disconnect pauses charging, constant SELL conditions give a stable command, a household load step changes it in the right direction, a late fill increases the target only once, future inventory remains protected, and a user Stop persists through restart.
