---
connie-title: GridX manual dispatch and command recovery
---

# 06 · Manual Charge, Discharge and Stop

[Team handoff](01-scope-and-decisions.md) · [Device wire format](05-simulator-execution.md) · [Order locking](07-order-reservations.md)

**Affects** — IoT service, PostgreSQL, Order's manual window RPC and web. Keep all device commands behind one IoT writer. Both user requests and automatic charging and discharging go through the same validation, revision allocation, outbox and receipt logic.

## Request rules

- Use the current approved owner, enrollment, house and meter. A start needs an online meter, a matching storage reading no older than 15 seconds and at most five seconds ahead, finite values, valid SoC and a positive directional limit. These are proposed defaults at the five-second cadence. Revalidate before publishing.
- Choose Charge or Discharge, positive kW up to the device limit and duration 5–1,800 seconds. Only discharge uses an integer reserve in basis points, defaulting to 20%. For an EV expose Charge and Stop only. Reject discharge at the service boundary. Require a fresh positive plug indication on charge and recheck it on publication. For manual discharge set the floor to `ceil(capacity_wh × reserve_bps / 10000)`. Never exceed full charge or discharge below the floor. Reject a start that cannot move energy. Explain early cutoff at the limit.
- Stop requires only the owner's authority and asset identity. It bypasses freshness, Order availability and command conflicts. Never make Stop contingent on a successful RPC to another service. Keep it available even when the UI cannot confirm whether the device started.
- Serialize starts on the asset. Reject an overlapping manual start. A trade renewal can supersede only a command for that same delivery run. Persist a user Stop as a [slot override](08-automatic-dispatch.md) before scheduling zero power. A page refresh must preserve it.

## Prevent a manual command from consuming a reservation

Use a short, durable **manual window** in Order. A separate availability check leaves a race with a concurrent device order. Under the same meter lock, block manual discharge on an asset with outstanding export reservations and manual charge on an asset with outstanding charge reservations. A manual command in the opposite direction can only help those reservations. Allow it only if it ends before the next device slot on the meter, including clock tolerance. Do not allow any manual starts during active device slots. Stop always remains available.

1. IoT creates an idempotent command intent with a UUID and fixed deadline. Call `AcquireManualWindow` without holding the IoT transaction open. Order uses the same meter lock as order creation. Reject a conflicting hold, existing window or overdue request. Otherwise record command ID, asset, action and absolute deadline. A retry returns the original decision.
2. Order refuses a new device reservation while the window is live. Existing reservations remain protected. Reject new manual starts if Order is unavailable. Failures before publication leave at most the original bounded window. A retry cannot extend it.
3. IoT locks the asset again, verifies the intent is still current, rechecks authority and expiry, and enqueues only if still valid. Stop can supersede an intent awaiting a grant. Close a superseded unused grant. An outage after grant cannot strand a permanent lock. To handle an uncertain grant response, retry only with the same command UUID and deadline. Require an unexpired grant for a new start. A closed window cannot be reopened by replay.
4. Close a published window only on a correlated terminal receipt proving idle or after its original deadline plus clock tolerance. Require a fresh idle reading measured after the last possible activity before subsequent device booking. Persist this cutoff in Order. Ignore delayed closes from earlier runs. No network call runs inside the other service's database transaction.

## Persistence and workers

| Data | Required invariants |
|---|---|
| Asset control state | Monotonic revision, latest intent and active source, keyed by registered asset. Lock before issuing or superseding. Never reset revision on enrollment changes. |
| Dispatch commands | Command UUID, owner, house, meter, asset, source, optional order, signed target, floor, ceiling, issue and expiry times, state, reason and applied power. Unique asset/revision and owner/idempotency key. Store normalized request fingerprint. |
| Command outbox | One immutable payload per command with due time, lease, attempts, publish time and last failure. Insert with the sendable command in one transaction. |
| Receipts | Deduplicate repeated device responses. Preserve event times and late evidence for audit. Only a matching identity and revision can affect the current run. |

A repeated key with the same request returns the original result, including when the battery has since changed. Reject changed input under that key. After durable acceptance return HTTP 202. The UI distinguishes waiting for publication, waiting for the device, running, stopped, ended, rejected and unconfirmed.

The worker claims due rows with bounded leases. Send Stop first, skip superseded or expired starts and retry transient failures with the same ID and absolute deadline. Use bounded backoff within the command lifetime. For automatic commands also verify the [current delivery revision and stream health](12-kafka-delivery-commitments.md). A stale or blocked commitment must never prevent Stop. An accepted Kafka record proves only publication. Route `BATTERY_COMMAND_STATUS` alongside `METER_REGISTERED`. Never regress a terminal state on an older receipt. Label a missing receipt unconfirmed, expose the last measured power and reconcile on receipt or fresh telemetry. A zero reading alone cannot prove which command ran.

## Completion tests

Exercise duplicate clicks, two tabs, a lost acknowledgement, Kafka unavailable, an expired request, and Stop while awaiting the Order grant. Race manual discharge against a new battery SELL and manual charge against a targeted BUY on the same asset. Require exactly one success per race. Test an overlapping charge, an allowed earlier charge, an old grant closing late, a crash after grant and an offline Stop. Confirm that the browser can close without stranding an active target.
