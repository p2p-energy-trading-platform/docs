---
connie-title: GridX device gateway routes and web experience
---

# 10 · Gateway routes and web experience

[Team handoff](01-scope-and-decisions.md) · [Service contracts](03-contracts.md)

**Affects** — API gateway and frontend web. Reuse the existing Devices, Trade and Order History views. No new navigation section or global trading bot setting is needed.

## Gateway implementation

Add an authenticated Order client and feature routes alongside the existing IoT client. Reuse the current typed request schemas, timeouts, error mapping and rate limit conventions. The authenticated principal supplies the user ID. Set exactly one `x-gridx-user-id` in Order gRPC metadata. Discard caller-supplied identity headers. Map the same principal into the IoT owner fields.

Proposed paths below use `/api/v1` as the prefix. The asset path starts at `/iot/houses/:houseId/assets`.

| HTTP route | Backend operation |
|---|---|
| GET asset path + `/discovered` | List eligible discoveries |
| POST asset path + `/:assetId/provision` | Add the selected device |
| POST asset path + `/:assetId/commands` | Charge, Discharge or Stop |
| GET asset path + `/:assetId/commands` and `/:assetId/commands/:commandId` | Active command, recent history and detail |
| GET `/orders/buy-availability` | Quote charging space by UTC slot, destination and asset. Household skips this call. |
| GET `/orders/sell-availability` | Quote for UTC slot, source, optional battery and reserve |
| POST `/orders` | Place an order through Order Service |
| GET `/orders` and `/orders/:orderId` | List and detail with source and filled quantity |
| POST `/orders/:orderId/cancel` | Existing cancellation request |
| GET `/orders/:orderId/delivery` | Owner-scoped IoT report, with order details for a future slot |
| POST `/orders/:orderId/delivery/resume` | Explicitly clear a user override and revalidate |

Define fixed paths before parameterized routes. Use `Idempotency-Key` on provisioning, command, resume and create operations. Retain the same key across a timeout. Use existing cancellation idempotency. Return 202 for accepted device commands. Keep conflicts distinct from outages. Use 400 for invalid input, 404 for inaccessible resources, 409 for a changed state or reservation conflict and 503 for unavailable dependencies. Keep manual-window RPCs internal. The gateway never consumes commitment records. Read the owner-scoped IoT report. While a newly matched order awaits its first commitment, show “Waiting for delivery confirmation” without inferring zero delivery or issuing commands.

## Devices

Use [the Add flow](04-device-provisioning.md). Combine registered devices, recent discoveries and readings by asset ID. Avoid using display names as keys. A registered device missing a reading should remain visible. Show the live kW, SoC, agreed limits, measurement age, requested target and end time. Reuse the owner-scoped house WebSocket for telemetry. Poll command details while waiting for results and refetch active state after reconnect. Scope caches to user, house, asset and order. Close stale control sheets on house or user change.

EV cards show plug state, SoC, current charging power, Charge and Stop. Disable Charge when full, disconnected or stale. Never show Discharge, minimum reserve or a SELL action for an EV. Keep the existing battery controls.

Example manual request

```json
{"action":"DISCHARGE","powerKw":1.25,"durationSeconds":600,"reserveBps":2000}
```

Stop sends `{"action":"STOP"}` with its own key. Allow Stop while pending or offline. During an active device delivery show that Stop pauses assistance for the slot and leaves the trade in place. A stopped run shows Resume only inside its authorized slot. For an unmatched future order provide Cancel instead.

Preview expected energy, end time and estimated SoC. A 5 kWh battery at 50% discharging at 1.5 kW for ten minutes supplies 0.25 kWh and ends around 45%. At a 48% reserve only 0.10 kWh is available, so preview a cutoff after about four minutes. Explain that manual charging may draw grid energy and discharge may serve household load.

## Trade

Replace the current demo availability and price assumptions in the submission path. Connect real order creation, history, cancellation and errors. Demo market charts may remain visibly labelled if unrelated to submission. Never silently use a demo quote to price an actual order. Keep existing limit and market choices. A market order still needs a user-entered price bound if live pricing is unavailable.

### Buy energy

Default to Household. Preserve the existing credit hold and submit without device fields. For Battery or EV show registered devices of the correct type only. Offer Add device when empty. On destination, device or slot change clear consent, discard the previous availability and query the current values. Keep a disconnected EV visible but unavailable.

```text
Buy energy                     18:00–18:30 local
Destination                    Household   [Battery]   EV
Device                         Home battery · 60%
Empty capacity                 4.00 kWh
Already reserved for charging  2.50 kWh
Half-hour charge limit         2.00 kWh
Available to charge            1.50 kWh
Amount                         1.00 kWh
Maximum price                  LKR 25.00 / kWh
[ ] Allow GridX to charge this device for the matched amount.
    The trade still settles if charging falls short.
                              [Review purchase]
```

Show the maximum quantity that fits, expected final SoC and delivery time. Clarify that the maximum relates to storage and that funds are checked separately. For an EV include “Keep the vehicle plugged in throughout the delivery slot.” Do not allow submission until authorization is checked. If the device becomes unavailable, preserve the draft, explain the conflict and require a new confirmation. Never redirect a device BUY to Household.

```json
{
  "side": "BUY",
  "orderType": "LIMIT",
  "buyDestination": "BATTERY",
  "assetId": "bat-grid01-house0003",
  "authorizeDispatch": true,
  "quantityWh": 1000,
  "pricePerKwh": 2500,
  "deliverySlotStart": "2026-12-23T12:30:00Z",
  "deliverySlotEnd": "2026-12-23T13:00:00Z"
}
```

For the EV equivalent use `"buyDestination": "EV"` and its registered asset ID. Do not include `reserveBps`. History shows matched quantity, added Wh, connection state and any shortfall. A disconnect prompts the user to reconnect and explicitly Resume while time remains. A settled purchase alone never increases the sell quote.

### Sell energy

```text
Sell energy                    18:00–18:30 local
Source                         Solar   [Stored battery]
Device                         Home battery · 70%
Keep at least                  20%
Stored                         7.00 kWh
Protected reserve              2.00 kWh
Other reservations             2.00 kWh
Half-hour discharge limit      2.00 kWh
Household allowance            0.50 kWh
Available to sell              1.50 kWh

Amount                         1.00 kWh
Minimum energy price           LKR 46.00 / kWh
[ ] Allow GridX to discharge this battery for the matched amount
    during this slot. Payment follows matched trades even if
    measured export falls short.
                              [Review sale]
```

- Default to Solar. Show “Based on rated solar capacity” and its real allocation limit. Selecting Stored battery opens the extra controls. With no battery, offer Add device. Keep EVs out of the source list. Clear consent when switching sides and remove all opposite-side fields.
- Fetch availability on source, slot, asset or reserve change. Ignore out-of-date responses. Show the locked reserve when other commitments exist. Preview never reserves energy. Disable confirmation for zero available energy, missing consent or stale preview.
- Accept kWh in 0.1 steps. Convert decimal input exactly to integer Wh and LKR to minor units. Align slots to UTC half hours, show local time and timezone and send both UTC bounds. Never infer a settlement amount from a mock fee rate.
- Display the selected source, limit, quantity, reserve and authorization before submission. On a changed maximum keep user input, refresh the quote and require another confirmation. Never silently change an amount or switch to Solar.

Example normalized gateway body for a battery-backed limit order

```json
{
  "side": "SELL",
  "orderType": "LIMIT",
  "sellSource": "BATTERY",
  "assetId": "bat-grid01-house0003",
  "reserveBps": 2000,
  "authorizeDispatch": true,
  "quantityWh": 1000,
  "pricePerKwh": 4600,
  "deliverySlotStart": "2026-12-23T12:30:00Z",
  "deliverySlotEnd": "2026-12-23T13:00:00Z"
}
```

The values illustrate the contract. Generate future dates at runtime. Use the SDK's expected integer representation at the transport boundary.

## State and error handling

| Reason | Suggested response |
|---|---|
| `EV_UNPLUGGED` | Connect the EV and refresh. If charging was interrupted, show Resume only after connection is verified. |
| `CHARGE_CAPACITY_INSUFFICIENT` | Show the available space after other reservations. Let the owner reduce the quantity or choose another slot. |
| `ASSET_NOT_PROVISIONED` | Open Add device for the current house. |
| `METER_OFFLINE` or `READING_STALE` | Show last measurement and Retry. Keep Stop visible. |
| `RESERVE_LOCKED` | Display the committed reserve and the last affected slot. |
| `SLOT_CONFLICT` or `MANUAL_WINDOW_ACTIVE` | Show the conflicting time and let the owner select another slot. |
| `ENERGY_INSUFFICIENT` | Show the refreshed maximum and the quantities reserved elsewhere. |
| `DELIVERY_PAUSED` or `INCOMPLETE_DATA` | Show the reason and available recovery action. Never infer physical success from payment. |

In Order History show source or destination, placed and filled Wh, cancellation status and a separate [delivery panel](09-delivery-and-settlement.md). Use actual records for financial status. Link to Devices for live controls. Test browser close, reload, two tabs, cross-user access and idempotent retry.
