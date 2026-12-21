---
connie-title: User Simulation - User Reuse Management
---

# 04 – User Reuse Management

## 1. Overview

Creating new accounts for every simulation execution may result in unnecessary account creation and test data accumulation.

Therefore, the simulator should support reusing previously created simulated accounts whenever appropriate.

## 2. Reuse Process

Before creating a new simulated user, the simulator should:

1. Identify the type of user required by the scenario.
2. Search for existing simulated users that satisfy the requirement.
3. Check whether the account belongs to the simulator.
4. Retrieve and verify the current GridX account status through the supported GridX APIs.
5. Check whether the account is already assigned to another active execution.
6. Check whether its current state is suitable for the scenario.
7. Select an eligible account or create a new one if none is available.

## 3. Reuse Considerations

An account should not be reused simply because it exists.

Some simulation scenarios may modify account information, wallet balances, trading history, or other platform data.

For example, a seller account that has already completed several trades may not be suitable for a scenario expecting a newly created account with an initial wallet balance.

The simulator must consider the previous state of an account before reusing it.

Possible approaches include:

- Reusing accounts when their existing state is suitable.
- Selecting accounts based on their previous activities.
- Creating new accounts when a clean account state is required.
- Preventing simultaneous assignment of the same account to conflicting executions.
- Releasing accounts after their assigned execution has completed.

The simulator must not assume that resetting an account is always possible. Any reset operation must use supported GridX functionality and must not bypass platform rules.
