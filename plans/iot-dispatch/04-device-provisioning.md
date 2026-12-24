---
connie-title: GridX owner provisioning of discovered devices
---

# 04 · Let an owner add a discovered battery or EV

[Team handoff](01-scope-and-decisions.md) · [Contracts](03-contracts.md)

**Affects** — IoT ingestion, PostgreSQL, gateway and web. Preserve the working meter activation flow. No operator seed, second meter claim or automatic promotion is required.

## User journey

1. The user finishes the meter claim. The simulator activates the house and starts sending readings and heartbeats. Allow up to a heartbeat interval, normally 60 seconds, for discovery.
2. **Energy & Assets → Devices → Add device** lists recent equipment for this house. Show device ID, type, capacity, supported power limits and last observation. For an EV also show plugged-in status and “Charging only”. A live unregistered device card can open the same dialog.
3. Selecting **Add battery** or **Add EV** explains that the owner will be able to control it. Trading consent is given separately when placing an order.
4. Confirm, refetch house details and discoveries, and show the device once under registered devices. If the reading is stale, show the last update and disable starts. A meter without a battery can still use the rest of GridX.

## Implement in IoT

- Continue storing unknown heartbeat assets in `iot_data.discovered_assets`. For matching identities update `last_seen_at` monotonically on each observation, including unchanged capabilities. Do this for registered assets too. Keep the existing identity-conflict checks. A delayed heartbeat must never rebind equipment.
- List by joining discoveries to the requested house and its approved `PRIMARY_OWNER` meter registration. Require a nonempty owner for every request. Exclude registered IDs with an anti-join to `iot_data.flexible_assets`. Use a configurable three-heartbeat observation window. Suppress stale discoveries and show “Waiting for device heartbeat” when appropriate. Unsupported types are read-only.
- Persist who added the device and under which meter claim, with timestamp, request key and observed identity. A small enrollment table linked to the registered asset is sufficient. Existing registered assets without an audited enrollment need explicit owner confirmation before control. Resolve such records through a “Confirm existing device” action with the same checks and fresh registered heartbeat evidence.
- In one transaction lock the claim, house and selected observation, recheck ownership and verify the asset belongs to the house. Require a supported BESS or EV type, finite positive capacity, valid directional limits and a matching recent storage reading. Never accept equipment parameters from the browser. Permit enrollment of an unplugged EV if its reading reports plug state. Require positive charging capability. Enforce zero discharge capability for EVs and never offer them as a SELL source. Only enable charging when a fresh reading confirms connection.
- Insert into `flexible_assets` and write the enrollment audit together. Keep the discovery observation for history. On conflict, return the same enrollment only for the same binding. Reject a changed owner, asset type or house. Concurrent Add calls must leave one registration.
- Check the current claim on every start, snapshot and renewal. On claim loss stop renewing, send a system Stop for the old run and restrict history to its original owner. Never transfer a prior trading authorization. Reassignment requires explicit confirmation by the new owner after the old binding is suspended.

For discovery expiration use receipt time as a liveness hint. Require fresh telemetry independently for provisioning and control. A recent replayed heartbeat alone is insufficient.

## Completion tests

Test an approved owner, a pending claim, another user, another house, duplicate Add, unchanged heartbeats, stale telemetry, contradictory type and a transferred meter. Verify the discovered list excludes added equipment and `GetHouse` returns the registered capabilities. Confirm that a normal heartbeat, a reading and the Add action each produce **zero device commands**.
