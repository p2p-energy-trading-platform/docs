---
connie-title: GridX dispatch baseline and critical defects
---

# 02 · What already works and what must change

[Team handoff](01-scope-and-decisions.md) · [Release tests](11-delivery-schedule-and-tests.md)

The project owner confirmed meter registration actuation works. Retain `ACTIVATE_METER` and `METER_REGISTERED` unchanged. Reuse the Kafka producer, connectors, MQTT client, response consumer, telemetry storage and web live feed. The registration test establishes a working route. It cannot verify fractional setpoints, timed operation or whether a battery stopped.

## Correct before enabling device writes

Paths below identify the inspected implementation. Use the behavior and symbols to locate them if the files move.

| Priority | Finding and reference | Fix and regression |
|---|---|---|
| Critical | In `iot-ingestion-dispatch/internal/actuation/commands.go`, `PowerKw` is an `int32` with `omitempty`. Zero disappears in JSON. In `iot-simulation/src/mqtt/actuationHandler.ts`, a missing numeric power is ignored. An isolated check reproduced continued discharge after this Stop. | Give storage commands their own required floating-point field. Test +1.25, −1.25 and explicit 0 through both languages. Missing power fails validation. |
| Critical | The simulator's handler accepts a house, asset and number without validating the battery action, expiry or ordering. `SimState.applyActuationCommand` sets a persistent target. SQLite can restore it after restart. | Use a strict action, revision, absolute expiry and local reserve. A delayed start must never undo Stop. Migrate existing SQLite files. |
| High | `internal/ingestion/actuation_handler.go` handles only registration. The simulator sends no receipt for a battery target. | Implement correlated battery receipts on the existing return route. Publishing to Kafka does not establish execution. |
| High | `internal/store/postgres/heartbeat_writer.go` intentionally keeps discovery separate. In `applyKnownAsset` unchanged capabilities skip the write, so asset `last_seen_at` can become stale while healthy. | Require explicit Add. Refresh asset observation time on unchanged heartbeats before using it to expire discoveries. |
| High | `internal/query/service.go` allows an empty owner filter. The local Mosquitto configuration allows anonymous connections. | Require identity on owner-scoped requests, restrict service-only RPCs and keep anonymous brokers isolated to local simulation. Authenticate and restrict publisher access before any shared deployment. |
| High | Order's `ResolveParticipant` checks rated solar for every SELL before any storage choice. `SlotCapacityWH` sizes a slot from rated solar alone. | Branch on source before the solar requirement. Preserve the ordinary path. Add a device ledger for stored energy and free space across slots. |
| High | Order's `RequestFingerprint` currently has no source, destination or asset. `releaseEnergy` updates only the solar ledger and treats a missing row as a no-op. | Include the device selection and consent in idempotency. Select the release routine by persisted source. Verify cancellation of a partially filled order. |
| Integration | The web `OrderPanel` uses a demo quote and the inspected gateway has no Order feature. Web `toAssetViews` displays readings even when no registered asset matches. | Wire the actual order endpoints, retain asset IDs and show explicit discovery, control and read-only states. |

## Reusable Kafka components

- Order already publishes through a PostgreSQL outbox. The `create_order_outbox` migration limits message types to `order.accepted` and `order.cancel_requested`. `OutboxRepository.Claim` serializes unpublished rows by aggregate and `insertOutbox` uses the order ID as key. Reuse the relay logic with a separately claimed delivery table and meter key.
- IoT already has partition workers, bounded queues, manual offset commits and rebalance callbacks. The current consumer subscribes explicitly to meter, heartbeat and actuation response topics. Give [delivery commitments](12-kafka-delivery-commitments.md) a distinct subscription and consumer group. The new payload is protobuf. Keep telemetry and command response decoders on their existing JSON paths.

## EV support to add

`iot-simulation/src/types/config.ts` already includes `ev`. The payload types have `plugged_in` and `v2g_capable`. The factory currently creates only stationary batteries. The generic power handler does not enforce EV direction or plug state. Reuse the existing IoT schema and add the [charge-only simulator rules](05-simulator-execution.md). Explicitly transmit both EV flags, including false values. Verify the Redis projection, live stream and web mapper retain them.

## Existing constraints

- The simulator advances storage every five seconds by default. Positive power charges, negative discharges. `House.calculateNetKw` subtracts storage power. A fresh seed has batteries on a subset of generating houses. Add a zero-solar battery fixture for tests. No fleet-wide change is required.
- Meter readings carry state of charge (SoC), capacity and applied power. Heartbeats carry directional power limits. Existing `GetHouse` and `GetLatestReading` expose most of the required data. A meter can stay online longer than a usable reading. Check both independently.
- Order supports one trading house per user, integer Wh in 100 Wh increments, 100–20,000 Wh per order, 30-minute UTC slots and a 24-hour booking horizon. New orders must precede slot start. The current SELL freshness rule is 60 seconds with at most five seconds of future skew. Use the stricter device rule for all device orders.
- Order's `RecordTrade` and `SettleNextTrade` already have the facts needed to distinguish a recorded trade from one confirmed by both orders. Billing already supports reservation, per-fill grid fees, retries and release. See [settlement](09-delivery-and-settlement.md).

## Verification evidence

The December 15 simulator baseline passed 176 tests. The December 23 review passed unit tests across 13 Order, Billing and IoT packages. These are baseline results. Run [the new cross-service cases](11-delivery-schedule-and-tests.md) before calling the module complete.

Related background includes [IoT live data](../iot/2026-11-12-iot-live-data-design.md), [current solar validation](../order_service/03-iot-energy-validation.md) and [grid provisioning](../gridx-workspace/iot-grids-sync.md). The new source-specific rules in this plan extend the existing solar-only design.
