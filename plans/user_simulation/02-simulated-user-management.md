# 02 – Simulated User Management

## 1. Overview

Simulated User Management defines how the GridX User Simulation application creates, identifies, stores, retrieves, reuses, and manages simulated GridX user accounts.

The application must manage simulated users automatically so that predefined simulation scenarios can use dedicated accounts without requiring operators to create or maintain users manually.

Each simulated user represents an independent GridX account that can participate in platform activities such as registration, authentication, buying, selling, and trading.

The simulator must maintain the relationship between its internally managed simulated users and their corresponding GridX accounts.

Simulated users must be distinguishable from real GridX users and must operate only within an approved simulation environment.

## 2. Simulated User Information

Each simulated user must maintain the following information:

- **Simulation User ID:** A unique identifier assigned internally by the simulator.
- **GridX User ID:** The identifier assigned to the account by the GridX platform.
- **Name:** The name associated with the simulated account.
- **Email:** The unique email address used for GridX registration.
- **GridX Role:** The role associated with the simulated user.
- **Account Status:** The current account status reported by GridX.
- **Management Status:** The current status maintained internally by the simulator.
- **Credentials:** Authentication information managed securely.
- **Created At:** The date and time when the simulated account was created.
- **Last Used At:** The date and time when the account was last used.
- **Execution Reference:** The simulation execution associated with the user.

## 3. User Creation and Registration

The simulator must be capable of creating dedicated simulated users through the existing GridX registration functionality.

It must follow the same supported registration process used by the GridX platform rather than directly inserting users into GridX database tables or bypassing existing registration and validation processes.

### 3.1 User Creation

When a scenario requires a simulated user, the simulator must first determine whether a suitable account already exists.

If no suitable account is available, it must create a new simulated user.

During account creation:

- Generate unique registration information for the simulated user.
- Assign an internal Simulation User ID.
- Submit the registration information through the supported GridX registration interface.
- Capture the GridX User ID returned by the platform.
- Maintain the account information for future retrieval.
- Ensure generated user information does not conflict with existing GridX accounts or use real users' personal information.

### 3.2 Registration Verification

Creating an account does not necessarily mean that the account is ready for simulation.

The simulator must verify that registration has completed successfully before making the account available to other modules.

Verification may include:

- Successful registration.
- Availability of the GridX User ID.
- Completion of required account activation steps.
- Valid account status.
- Successful authentication.
- Availability of required account information.

The verification process must follow the actual GridX registration and authentication workflows.

### 3.3 Registration Failure Handling

The simulator must identify and handle registration failures.

Possible failures include:

- Duplicate email addresses.
- Invalid registration information.
- Registration rejection.
- External service failures.
- Registration timeouts.
- Incomplete registration workflows.

A failed or incomplete registration must not be treated as an active simulated user.

The simulator should record the failure and determine whether the operation can be retried or whether the account should be marked as failed.

## 4. User Retrieval

The simulator must provide a centralized mechanism for retrieving previously created simulated users.

Other modules should be able to request a simulated user without needing to understand how the account was originally created or stored.

The retrieval process should support:

- Retrieving a user using the Simulation User ID.
- Retrieving a user using the GridX User ID.
- Finding available simulated users.
- Finding users associated with a particular role.
- Finding users assigned to a particular execution.
- Retrieving the account information required by a scenario.

The simulator should maintain a dedicated storage mechanism for simulated user records.

When a scenario requests a user, the user management module should retrieve the corresponding record, verify its current status, and provide the required information to the requesting module.

Authentication credentials and tokens must be handled separately from ordinary user information and protected appropriately.

## 5. User Reuse

Creating new accounts for every simulation execution may result in unnecessary account creation and test data accumulation.

Therefore, the simulator should support reusing previously created simulated accounts whenever appropriate.

### 5.1 Reuse Process

Before creating a new simulated user, the simulator should:

1. Identify the type of user required by the scenario.
2. Search for existing simulated users that satisfy the requirement.
3. Check whether the account belongs to the simulator.
4. Verify that the GridX account is still valid.
5. Check whether the account is already assigned to another active execution.
6. Check whether its current state is suitable for the scenario.
7. Select an eligible account or create a new one if none is available.

### 5.2 Reuse Considerations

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

## 6. User Status Management

The simulator must maintain the management status of each simulated user throughout its lifecycle.

These statuses represent the internal management state of the simulator. They must not be confused with the actual account statuses maintained by GridX.

The following internal statuses may be used:

| Status | Description