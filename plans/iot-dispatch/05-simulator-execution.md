---
connie-title: GridX simulator battery and EV charging execution
---

# 05 · Bounded battery commands and receipts

[Team handoff](01-scope-and-decisions.md) · [IoT command service](06-manual-dispatch.md)

**Affects** — TypeScript simulator, SQLite, Go actuation producer and response decoder. Registration already works. Keep its payload and routing intact. Use one storage message for BESS and EV with a required power value. Keep the planned action name `SET_BATTERY_POWER` for both. Resolve the device type from local inventory. Deploy the simulator handler before enabling the new sender.

## Minimal EV model

- Add a deterministic EV to the simulator fixture using a stable ID such as `ev-grid01-house0003`. Use 40 kWh capacity, 50% initial charge, 7.2 kW charging, zero discharge. Let it share the house with the stationary battery. Preserve existing battery assignments and support idempotent insertion for an existing SQLite seed.
- Reuse the flexible asset and tick logic. Persist `plugged_in` for EVs. Default the fixture to connected and allow a simulator test switch for unplug/replug. Send `v2g_capable=false` on the heartbeat and explicit `plugged_in` on each meter reading. Omit EV-only fields on stationary batteries. Leave the EV visible when disconnected.
- Reject any negative EV power, even through a direct device command. Check connection on acceptance and each tick. If unplugged, immediately clear target and applied power, persist, report `EV_UNPLUGGED` and stay idle on reconnect until a new authorized command. Always accept a valid newer Stop.
- No driving simulation, vehicle-to-grid, trips, departure settings, recurring schedules or charger-specific protocol. Full EVs stay full until the test fixture is reset.

## Wire examples

```json
{
  "action": "SET_BATTERY_POWER",
  "command_id": "b40357e6-9f41-48cd-88dc-736179712a01",
  "revision": 42,
  "meter_id": "meter-grid01-house0003",
  "house_id": "grid01-house0003",
  "asset_id": "bat-grid01-house0003",
  "timestamp": "2026-12-23T12:00:00Z",
  "expires_at": "2026-12-23T12:00:15Z",
  "power_kw": -1.25,
  "min_stored_wh": 1600,
  "max_stored_wh": 5164
}
```

```json
{
  "event_type": "BATTERY_COMMAND_STATUS",
  "timestamp": "2026-12-23T12:00:05Z",
  "data": {
    "command_id": "b40357e6-9f41-48cd-88dc-736179712a01",
    "revision": 42,
    "house_id": "grid01-house0003",
    "meter_id": "meter-grid01-house0003",
    "asset_id": "bat-grid01-house0003",
    "state": "APPLIED",
    "applied_power_kw": -1.25,
    "reason": ""
  }
}
```

On the device wire positive charges, negative discharges and zero stops. `min_stored_wh` is the absolute discharge floor, including protected future inventory during trade execution. Convert percentages once on the server. Use a required Go `float64` field without `omitempty`. Require `max_stored_wh` for positive commands. Use the [BUY ceiling](08-automatic-dispatch.md) for automatic charging and full capacity for manual charging. For charge set the floor to zero. For discharge use full capacity as the ceiling. Represent full capacity in whole Wh rounded down. Preserve exact SoC internally and use the same whole-Wh convention for stopping and reporting. A Stop carries a new higher revision, explicit zero power and zero bounds. Stop always bypasses energy and plug constraints. Missing power is invalid. Keep IDs and timestamps unchanged on retransmission.

## Execution sequence

1. Request MQTT subscription QoS 1 explicitly. Validate an exact supported action before reading the payload. Validate active house, meter binding, asset ID, timestamps, finite power, valid floor and positive safe integer revision. Reject unknown or inactive devices. If correlation is impossible, log and drop. Retire the old unversioned numeric command branch.
2. Add a SQLite migration for existing databases. Store each asset's highest revision, command ID, immutable payload fingerprint, start, deadline, floor, ceiling, target, state and latest receipt. Persist changes before acknowledgement. Clear legacy targets without deadlines. A new start must be unexpired and immediately applicable. Reject future starts outside clock tolerance. The scheduler lives in IoT.
3. A lower revision never acts. For the same revision and identical payload replay the recorded result without reapplying energy. Reject a different payload under the same revision. A newer Stop invalidates all older starts, clears target and applied power, persists the idle state and emits `STOPPED`. Honor an authenticated newer Stop even on delayed arrival. A delayed old Stop cannot cancel a newer run.
4. Persist `ACCEPTED` for a valid new target. Advance energy only in the normal asset tick. Use the configured tick length and the overlap of that tick with the valid command window. Clamp power to directional limits. For discharge, additionally limit energy to `max(0, stored_wh - min_stored_wh)`. For charge, cap the tick energy at `max(0, min(max_stored_wh, capacity_wh) - stored_wh)`. Use unrounded internal energy for this clamp so repeated messages cannot exceed the ceiling. Stop at the lower of the confirmed target or physical capacity. The simulator currently assumes ideal efficiency. A partial final tick must conserve energy, with zero target after the deadline.
5. Report `APPLIED` on the first applied tick. Report `ENDED` with `RESERVE`, `TARGET_REACHED`, `FULL`, `EV_UNPLUGGED`, `EXPIRED` or `SUPERSEDED` when applicable and `REJECTED` with a stable reason for invalid commands. If already at the floor, end immediately without a false applied receipt. A device already at its charging ceiling behaves symmetrically. Keep normal meter telemetry at its existing cadence.
6. Persist active device SoC and control state together on every affected tick. The previous bulk flush interval can lose recent discharge on a crash. On restart keep the revision, clear pre-migration or expired targets, and fail idle for interrupted runs with `RESTARTED` as the end reason. Report the terminal receipt after reconnect. Never simulate unobserved downtime or restore a stopped target.

## Verify

Run registration and battery messages through the same handler. Check duplicate, stale, delayed and reordered packets. Kill and restart after Stop before the old periodic flush. With 1 kW solar and 2 kW load expect −2.25 kW net at +1.25 charging, +0.25 kW at −1.25 discharging and −1 kW at zero. At 2 kW discharge for exactly 90 seconds the battery should lose 50 Wh. Repeat with a 25 Wh margin above its floor and verify it stops there.
