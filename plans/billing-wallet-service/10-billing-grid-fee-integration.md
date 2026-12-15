---
connie-title: Billing Service - Grid Fee Integration
---

# Grid fee settlement changes

The energy price and grid transfer fee remain separate throughout matching and settlement. Billing combines them into a single buyer debit and records the amounts credited to the seller, platform, and grid-fee clearing account.

The Matching Engine determines the applicable grid tariff at execution time. Billing is responsible for monetary calculations, rounding, settlement, and accounting.

All monetary amounts are represented in LKR minor units, where 100 minor units = 1 LKR. Energy quantities are represented in Wh, where 1,000 Wh = 1 kWh.

## 1. Protobuf and SDKs

The following fields were added to `protobuf/proto/gridx/billing/v1/order_billing.proto`.

| Message | Field | Description |
|---|---|---|
| `SettleTradeRequest` | `int64 grid_fee_per_kwh = 10;` | Grid transfer rate applied at execution, in LKR minor units per kWh. Zero is valid. |
| `SettleTradeResponse` | `int64 grid_fee_amount = 7;` | Grid fee charged for this fill, in LKR minor units. |

The existing price fields have the following semantics.

- `SettleTradeRequest.price_per_kwh` is the seller's executed energy price, excluding grid and platform fees.
- `ReserveCreditsRequest.max_price_per_kwh` is the buyer's maximum combined energy and grid price per kWh, excluding the buyer platform fee.
- `SettleTradeResponse.trade_value` is the gross energy value, excluding grid and platform fees.

`TradeExecuted` already carries `execution_price`, `grid_fee_per_kwh`, and `grid_rule_version`.

## 2. Billing Wallet Service

### 2.1. RPC and domain validation

In `internal/transport/grpc/services/order_handler.go`, Billing maps `grid_fee_per_kwh` into `domain.SettleRequest` and returns the calculated `grid_fee_amount` in `SettleTradeResponse`.

In `internal/domain/settlement.go`, Billing validates that:

- The traded quantity is positive.
- The energy price is positive.
- The grid rate is nonnegative.
- The combined energy and grid price does not exceed the reserved maximum price.
- The energy value does not round to zero.
- The resulting buyer debit does not exceed the remaining reservation.
- Monetary calculations do not overflow `int64`.

The combined price must satisfy:

```text
energy_price_per_kwh + grid_fee_per_kwh <= reserved_max_price_per_kwh
```

The comparison is performed using overflow-safe arithmetic.

Billing does not maintain a grid tariff cache or independently look up the current grid transfer rule. It uses the rate supplied for the executed trade.

### 2.2. Settlement calculations

Billing performs all monetary calculations using integer arithmetic and round-half-up rounding.

The combined energy-and-grid amount is rounded once. The energy amount is rounded separately using the existing rule, and the difference is assigned to the grid fee.

```text
energy_amount    = round_half_up(quantity_wh × energy_price_per_kwh / 1000)

energy_plus_grid = round_half_up(
    quantity_wh × (energy_price_per_kwh + grid_fee_per_kwh) / 1000
)

grid_fee_amount  = energy_plus_grid − energy_amount
```

This ensures that the recorded energy and grid components always add up to the rounded combined charge.

Both platform fees remain based exclusively on the energy amount.

```text
buyer_platform_fee  = round_half_up(energy_amount × buyer_fee_bps / 10000)

seller_platform_fee = round_half_up(energy_amount × seller_fee_bps / 10000)
```

The buyer platform fee rate is locked when the reservation is created. The seller platform fee rate is determined by the fee configuration effective at the trade's execution time.

The final settlement amounts are calculated as follows.

```text
buyer_debit     = energy_plus_grid + buyer_platform_fee
seller_credit   = energy_amount − seller_platform_fee
platform_credit = buyer_platform_fee + seller_platform_fee
grid_credit     = grid_fee_amount
```

Every settlement must satisfy the accounting invariant:

```text
buyer_debit = seller_credit + platform_credit + grid_credit
```

### 2.3. Reservation and rounding buffer

The reservation RPC requires no additional grid-fee field because the buyer's maximum price already represents the combined energy and grid price.

Billing calculates the reservation using the maximum combined price, the buyer platform fee on that upper bound, and a rounding buffer.

```text
maximum_value   = round_half_up(quantity_wh × max_price_per_kwh / 1000)

maximum_fee     = round_half_up(maximum_value × buyer_fee_bps / 10000)

reserved_amount = maximum_value + maximum_fee + rounding_buffer
```

Calculating the reservation fee on the maximum combined value provides a conservative upper bound. At settlement, the actual platform fee is calculated only on the energy value.

#### Partial-fill rounding

The previous fixed rounding buffer of 50 minor units was insufficient for some valid partial-fill scenarios.

The current Order Service quantity constraints are:

| Constraint | Value |
|---|---:|
| Minimum order quantity | 100 Wh |
| Quantity increment | 100 Wh |
| Maximum order quantity | 20,000 Wh |
| Maximum possible fills, assuming 100 Wh minimum fills | 200 |

Billing now calculates a quantity-dependent rounding buffer in `internal/domain/money.go`.

```text
maximum_fills   = ceil(quantity_wh / 100)

rounding_buffer = max(50, ceil(maximum_fills × 1.1))
```

The allowance accounts for per-fill monetary rounding, platform fee rounding, and the maximum supported platform fee rate of 20%.

| Order quantity | Maximum fills | Buffer in minor units |
|---|---:|---:|
| 1 kWh | 10 | 50 |
| 2 kWh | 20 | 50 |
| 5 kWh | 50 | 55 |
| 10 kWh | 100 | 110 |
| 20 kWh | 200 | 220 |

Unused reservation amounts are returned to the buyer when the reservation is released.

Existing reservations retain their original reserved amounts.

**Production requirement:** The rounding bound assumes that individual fills respect the 100 Wh quantity increment. This must remain consistent across the trading services.

### 2.4. Ledger and storage

A new migration has been created.

The migration:

- Extends the permitted ledger account types.
- Creates the `GRID_FEE_CLEARING` system account.
- Adds `grid_fee_per_kwh` and `grid_fee_amount` to `trade_settlements`.
- Enforces nonnegative values for both columns.
- Defaults existing settlements to zero for both fields.

The settlement journal supports four ledger entries.

| Account | Entry |
|---|---|
| Buyer wallet | Debit the combined charge and buyer platform fee |
| Seller wallet | Credit the energy value less the seller platform fee |
| `PLATFORM_REVENUE` | Credit both platform fees |
| `GRID_FEE_CLEARING` | Credit the grid transfer fee |

Ledger entries with zero amounts are omitted.

Wallet updates, hold consumption, ledger entries, settlement records, and outbox events are committed in the same database transaction.

Grid transfer fees are accounted for separately from platform revenue. The ultimate recipient of these funds must be confirmed before implementing payouts from the clearing account.

The down migration prevents the removal of recorded nonzero grid rates or charges to preserve historical settlement and replay information.

### 2.5. Idempotency and retries

Settlement idempotency continues to use the trade UUID.

The implementation in `internal/store/postgres/settlement_repo.go` persists the executed grid rate and calculated grid amount alongside the existing settlement details.

| Scenario | Expected behaviour |
|---|---|
| Identical trade retry | Return the original settlement amounts with `already_settled=true` |
| Same trade UUID with a different grid rate | Return `IDEMPOTENCY_CONFLICT` |
| Different grid rate resulting in the same rounded amount | Return `IDEMPOTENCY_CONFLICT` |
| Retry after a grid tariff update | Return the original settlement amounts |
| Historical settlement with a zero grid rate | Replay successfully with a zero grid charge |
| Concurrent identical retries | Create exactly one settlement and journal |

A successful replay does not create additional ledger entries, consume the reservation again, or publish duplicate settlement events.

### 2.6. Outbox events

The existing `billing.trade.settled` event now includes two additional fields.

```json
{
  "grid_fee_per_kwh": 400,
  "grid_fee_amount": 800
}
```

The event retains the existing energy value, platform fees, buyer debit, seller credit, and platform credit fields.

Downstream consumers can reconcile the settlement using:

```text
buyer_debit = seller_credit + platform_credit + grid_fee_amount
```

The existing `billing.wallet.updated` events continue to reflect the resulting buyer and seller wallet balances.

## 3. Matching Engine and Order Service

### 3.1. Matching Engine responsibilities

The Matching Engine must:

- Load grid transfer rules from the compacted `grid.transfer` topic.
- Resolve the directed rule from the seller's grid to the buyer's grid.
- Reject routes that are not allowed.
- Consider the combined energy and grid price when determining whether an order can match.
- Publish the applied energy price, grid rate, and rule version on each `TradeExecuted` event.

The execution price and grid rate must remain separate in the published event.

### 3.2. Order Service responsibilities

Order Service must:

- Reserve buyer credits using the maximum combined energy and grid price.
- Forward `TradeExecuted.execution_price` as `SettleTradeRequest.price_per_kwh`.
- Forward `TradeExecuted.grid_fee_per_kwh` as `SettleTradeRequest.grid_fee_per_kwh`.
- Preserve the original trade UUID and execution timestamp.
- Persist settlement work and retry failed settlement requests using the original execution details.
- Retain the applied grid rule version for auditing.

A tariff update after execution must not change the settlement amounts for an already executed fill.

### 3.3. Reservation release

Order Service should submit individual fills with:

```text
buy_order_final = false
```

Once the BUY order reaches a terminal state, Order Service should call `ReleaseReservation` only after the cumulative successfully settled quantity equals the authoritative filled quantity.

```text
authoritative_filled_wh = original_quantity_wh − remaining_quantity_wh

release_allowed =
    buy_order_is_terminal
    AND successfully_settled_wh = authoritative_filled_wh
```

This handles both event arrival orders:

- Trade events arrive before the terminal order update.
- The terminal order update arrives before all trade events.

Duplicate trade events must not increase the cumulative settled quantity more than once.

The reservation expiry sweeper remains a safety mechanism for abandoned reservations. Hold expiry must allow sufficient time for outstanding settlement retries.

## 4. Development grid-fee seeder

Add a workspace task such as:

```bash
task seed-grid-fees
```

The seeder should:

- Read grid IDs from `iot-simulation/config/grids.yaml`.
- Maintain development tariffs and allowed routes in a separate configuration file.
- Publish protobuf-encoded `GridTransferRule` records to the compacted `grid.transfer` topic.
- Use `seller_grid_id:buyer_grid_id` as the Kafka message key.
- Treat each direction as an independent transfer rule.
- Increment the rule version when a tariff or permission changes.
- Publish a higher-version rule with `allowed=false` for routes removed during reseeding.
- Populate `updated_at` for each published rule.

Repeated seeding with unchanged configuration should preserve the existing rule versions.

## 5. Additional info/decisions

- Confirm the beneficiary and payout mechanism for `GRID_FEE_CLEARING`.
- Confirm that the 100 Wh minimum fill increment is guaranteed across trading services.
- Define the development grid tariffs and permitted transfer routes.
