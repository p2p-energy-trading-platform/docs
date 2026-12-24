---
connie-title: GridX storage API and message contracts
---

# 03 · Agree contracts before splitting the work

[Team handoff](01-scope-and-decisions.md) · [Gateway routes](10-gateway-and-web.md)

**Owners** — protobuf, Order, IoT, gateway. The names below define the proposed shared contract. Use existing package conventions. Add fields with unused numbers and regenerate Go and TypeScript SDKs in the current v2 line. Keep existing meter registration, live reads, order acceptance and wallet contracts compatible.

## Order API

Extend `protobuf/proto/gridx/order/v1/order_service.proto`. The inspected `CreateOrderRequest` ends at tag 7 and `Order` at 15. Check for concurrent additions before assigning tags.

```proto
enum SellSource {
  SELL_SOURCE_UNSPECIFIED = 0;
  SELL_SOURCE_SOLAR = 1;
  SELL_SOURCE_BATTERY = 2;
}

enum BuyDestination {
  BUY_DESTINATION_UNSPECIFIED = 0;
  BUY_DESTINATION_HOUSEHOLD = 1;
  BUY_DESTINATION_BATTERY = 2;
  BUY_DESTINATION_EV = 3;
}

// Proposed additions inside CreateOrderRequest
// SellSource sell_source = 8;
// string asset_id = 9;
// bool authorize_dispatch = 10;
// optional uint32 reserve_bps = 11;
// BuyDestination buy_destination = 12;
```

Persist and return the normalized selection, asset, applicable reserve and authorization on order detail and history. Reject unknown enum values and fields from the opposite side. Require explicit authorization for every device order. Never default an invalid destination to Household.

| Side and choice | Required validation |
|---|---|
| BUY omitted or Household | Default omitted destination to Household. No asset, reserve or dispatch authorization. |
| BUY Battery or EV | Require the matching registered asset ID, charge capability and authorization. Require `plugged_in=true` for an EV. Reject reserve fields. |
| SELL omitted or Solar | Default omitted source to Solar. No asset, reserve or dispatch authorization. |
| SELL Stored battery | Require a registered stationary battery, explicit authorization and reserve of 0–10,000 basis points. 2,000 means 20%. A 100% reserve yields zero availability. Reject an EV regardless of capabilities. |

Add `GetBuyAvailability(slot_start, buy_destination, asset_id)` for Battery and EV. Return `capacity_wh`, `stored_wh`, `headroom_wh`, `reserved_charge_wh`, `slot_limit_wh`, `available_wh`, measurement time, optional plug state, eligibility and reason. This quotes storage capacity only. The existing credit hold still decides affordability at submission.

Add `GetSellAvailability(slot_start, sell_source, asset_id?, reserve_bps?)` using the existing caller identity. Return `available_wh`, `slot_limit_wh`, `usable_wh`, `reserved_wh`, `house_allowance_wh`, `effective_reserve_bps`, measurement time, eligibility and reason. Omit inapplicable fields for Solar. Preview is read-only. Creation always repeats validation. Return a useful zero with a reason when the source is unavailable.

### Internal Order operations for IoT only

| RPC | Input and result |
|---|---|
| `AcquireManualWindow` | Verified owner, meter, asset, command UUID, action and requested end. Under the meter lock grant one bounded window or return the blocking slot. A repeated UUID returns its original deadline. |
| `CloseManualWindow` | Same identity and command UUID, with confirmed end time. Ignore a stale close for another run. Without a confirmed close the original window expires by time. |

Keep both manual-window RPCs internal and avoid calling IoT back inside their transactions.

## Kafka contract from Order to IoT

Add `DeliveryCommitmentEvent` to the Order v1 protobuf package, proposed file `proto/gridx/order/v1/delivery_commitment.proto`. Generate the Go types for both services. Topic `order.delivery_commitment.v1` uses the exact UTF-8 meter ID as the commitment key. The value is a binary protobuf envelope with a `oneof` for a full commitment or a partition progress marker. The [producer and consumer guide](12-kafka-delivery-commitments.md) defines when to send each.

| Commitment fields | Meaning |
|---|---|
| `event_id`, `order_id`, `revision`, `occurred_at` | Stable event UUID across retries, device order UUID, strictly increasing uint64 per order, UTC timestamp. Revisions order changes. |
| `owner_user_id`, `house_id`, `meter_id`, `asset_id`, `asset_type` | Server-resolved binding for this side only. Exclude wallet and counterparty details. |
| `slot_start`, `slot_end`, `side`, `sell_source`, `buy_destination`, `authorize_dispatch` | UTC interval, direction and authorized selection. Use the order enums. |
| `state`, `reason`, `confirmed_wh`, `held_wh`, `capacity_wh` | WAITING, READY, SUSPENDED or CLOSED. Quantities are integer Wh. Confirmed quantity is cumulative. |
| SELL only | `reserve_bps`, `household_allowance_wh` and `protected_floor_wh` including future export holds |
| BUY only | `protected_ceiling_wh` after other protected charging space |

Use explicit presence for directional limits so a missing limit cannot become a permissive zero. Reject unspecified state and impossible combinations. Progress markers carry the source check time in UTC and destination partition. They have no order data and never grant consent or modify a target.

## IoT API

Add a dispatch service beside `protobuf/proto/gridx/iot/v1/iot.proto`. Keep the current owner-scoped reads. Use authenticated service calls for the internal snapshot.

| RPC | Inputs | Returns |
|---|---|---|
| `ListDiscoveredAssets` | Owner, house | Eligible observed devices with ID, type, capacity, directional limits, last seen and eligibility reason |
| `ProvisionAsset` | Owner, house, asset, idempotency key | Registered asset and enrollment time |
| `GetStorageSnapshot` | Owner, house, asset, internal caller | Resolved meter, grid, enrollment and ownership state, meter status, capability values, asset type, SoC, stored energy, applied power, optional plug state, consumption, net power, measurement time and sequence |
| `CreateDispatchCommand` | Owner, house, asset, key, action, optional positive kW, duration seconds, optional discharge reserve | Command ID, revision, requested signed power, deadline and state |
| `GetDispatchCommand`, `ListDispatchCommands` | Owner, house, asset, command ID or bounded page | Command status, source, times, applied power, terminal reason and active run |
| `GetDeliveryReport` | Owner and order ID | Slot, asset, direction, confirmed Wh, measured device charge or site export Wh, coverage, shortfall if known, state, last observation and override |
| `ResumeDelivery` | Owner, order ID, key | Current override state after validating active slot and authorization |

Use UTC protobuf timestamps, finite kW for physical power and integer Wh for allocations. Convert energy and money once at the web boundary. Gateway must follow existing 64-bit value handling and reject unsafe numbers. Restrict queries to the authenticated user's resources. Return stable machine-readable reasons with existing gRPC error conventions.

## Existing transport

```text
IoT → Kafka iot.actuation.commands → MQTT gridx/actuation/commands
Simulator → MQTT gridx/actuation/response → Kafka iot.actuation.response
```

The [simulator contract](05-simulator-execution.md) defines both JSON messages. Keep Kafka keyed by server-resolved meter ID. Use one shared fixture set for delivery revisions, suspension, progress markers, charging ceilings, EV unplug, signed power, Stop, stale revision, status, availability, partial fills and expired slots. The public API never accepts a raw MQTT envelope, command source, device revision, measured SoC or owner override.
