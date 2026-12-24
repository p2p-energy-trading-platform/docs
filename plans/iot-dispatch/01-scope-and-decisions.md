---
connie-title: GridX dispatch scope and team handoff
---

# 01 · Buying energy for storage and selling from a battery

**Implementation baseline · 24 December 2026 · Web, simulated stationary batteries and charge-only EVs**

Owners place their own orders. For a BUY they choose Household, Battery or EV. For a SELL they choose Solar or Stored battery. Only confirmed quantities on explicitly authorized device orders trigger automatic dispatch in the delivery slot. An owner can always request Stop.

## Product decisions

| Choice | Behavior for this release |
|---|---|
| Normal SELL | Default to **Solar** for existing clients. Preserve the solar allocation rule. The site may export its surplus. No battery command follows. |
| Stored energy SELL | Choose **Stored battery**, select an added battery, inspect the available amount and explicitly authorize discharge for that order. Allow a battery with no rated solar. |
| Household BUY | Default for existing clients. Keep the existing BUY credit hold. No command. |
| Battery BUY | Choose a registered battery and authorize automatic charging. Reserve free space and buyer credits. Once the slot closes, fresh measured stored energy can support a later SELL. |
| EV BUY | Choose an added, plugged-in EV. Reuse automatic charging with the same capacity and time checks. EVs support Charge and Stop only. |
| Automation | Execute the user's matched device order even with the browser closed. No automated bidding, price rules, charging schedules or driving model. |
| Inventory | Order reserves export energy and charging space separately. IoT owns enrollment, telemetry, commands and measurement. Give no advance credit for expected charging or discharge. |
| Payment | Keep existing per-fill settlement. Show measured delivery and shortfalls separately. No automatic refund, penalty or second settlement. This is a simulation with best-effort delivery. |
| Controls | Owners can add discovered devices. Stationary batteries support Charge, Discharge and Stop. EVs cannot discharge or sell. |

**Slot rule.** A device-targeted order has exclusive use of its meter's half-hour slot. It can receive multiple fills. Check both directions so an existing live or filled order also prevents a device booking in that slot. Ordinary Household and Solar orders retain their existing behavior in slots without a device booking. Future slots may use different devices. A battery BUY targets an increase in stored energy. A battery SELL targets site export. Solar and household use affect grid flow in both cases.

This is the complete release scope. A combined-source order, multi-battery coordination, automated trading, physical-device integration and monetary enforcement require separate product decisions. None is needed to demonstrate the complete workflow below.

## How the pieces connect

```text
Owner → web → gateway → IoT → discover, add and command a battery or EV
                     → Order → quote, validate and reserve the source or destination
Order → delivery outbox → Kafka order.delivery_commitment.v1
      → IoT consumer → local PostgreSQL commitments
IoT controller → local commitments + live telemetry → existing command path → simulator
Simulator → meter readings and command receipts → IoT → owner
Order → existing Billing worker → payment per fill
```

**Kafka carries delivery changes.** Order publishes a complete, versioned commitment when a device order or its protected limits change. IoT stores the latest state and evaluates only due meters locally every five seconds. A change can wake a worker sooner. Replay and recovery use Kafka. No fleet query or periodic reconciliation call to Order is required.

Keep gRPC for on-demand storage snapshots, manual control windows and user-facing requests. Keep the existing command and response topics for physical actuation. See [12 · Kafka delivery commitments](12-kafka-delivery-commitments.md) for the handoff between Order and IoT.

## Work packages

| Document | Primary implementer | Done when |
|---|---|---|
| [02 · Current behavior and defects](02-baseline-and-defects.md) | Leads and QA | Regression cases exist for the failure modes. |
| [03 · API and message contracts](03-contracts.md) | Protobuf and API | Generated clients and shared fixtures compile. |
| [04 · Device provisioning](04-device-provisioning.md) | IoT | A primary owner can add a discovered battery or EV once. |
| [05 · Simulator execution](05-simulator-execution.md) | Simulator | Limits, Stop, replay and restart work locally. |
| [06 · Manual dispatch](06-manual-dispatch.md) | IoT | Commands survive retries and report actual results. |
| [07 · Energy and charging space reservations](07-order-reservations.md) | Order | Concurrent orders cannot overbook energy or empty space. |
| [08 · Automatic charging and discharge](08-automatic-dispatch.md) | Order and IoT | A confirmed fill drives one bounded controller per meter. |
| [09 · Delivery and settlement](09-delivery-and-settlement.md) | IoT and Billing QA | Payment stays independent and shortfalls are visible. |
| [10 · Gateway and web](10-gateway-and-web.md) | API and web | Owners can complete the flow using real APIs. |
| [11 · Team schedule and release tests](11-delivery-schedule-and-tests.md) | Integration lead | All release cases pass together. |
| [12 · Kafka delivery commitments](12-kafka-delivery-commitments.md) | Order, IoT and infrastructure | Both device directions survive retries, reordering, disconnects and replay. |

The files describe a proposed implementation. The registration round trip was tested by the project owner. Device dispatch remains to be implemented and verified.
