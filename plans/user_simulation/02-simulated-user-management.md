---
connie-title: User Simulation - Simulated User Management
---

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
