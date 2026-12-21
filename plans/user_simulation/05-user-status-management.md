---
connie-title: User Simulation - User Status Management
---

# 05 – User Status Management

## 1. Overview

User Status Management defines how the GridX User Simulation application tracks and manages the internal status of simulated users throughout their usage.

The simulator must maintain an internal management status for every simulated user to determine whether the account is available, being processed, assigned to an execution, or no longer suitable for simulation.

These statuses represent the management state maintained by the simulator. They must remain separate from the actual account statuses reported by the GridX platform.

The user management module must consider both internal management statuses stored in SQLite and actual account statuses retrieved through GridX APIs when determining whether a simulated account can participate in a scenario.

## 2. Internal User Statuses

The simulator must maintain a defined set of internal statuses to represent the different states of a simulated user.

The following statuses should be supported:

- **CREATED:** The internal simulated user record has been created, but account registration or verification may not yet be complete.
- **PENDING:** Account registration, verification, or another required operation is still in progress.
- **ACTIVE:** The simulated user has completed the required verification and is available for simulation.
- **IN_USE:** The simulated user is currently assigned to an active simulation execution.
- **INACTIVE:** The simulated user is temporarily unavailable for simulation.
- **FAILED:** Account creation, registration, or validation has failed.
- **CLEANUP_PENDING:** The simulated user has been selected for cleanup, but the cleanup process has not been completed.
- **CLEANED:** The simulator has completed the applicable cleanup operations for the simulated user.

These statuses must be used consistently across the user management module and other simulation components.

## 3. Status Management

The simulator must update the internal status of a simulated user whenever a relevant lifecycle event occurs.

Typical status changes include:

- When a new simulated user record is created, its status becomes `CREATED`.
- When registration or verification begins, its status becomes `PENDING`.
- When registration and required verification are successful, its status becomes `ACTIVE`.
- When assigned to an execution, its status becomes `IN_USE`.
- When an account becomes temporarily unavailable, its status becomes `INACTIVE`.
- When account creation or validation fails, its status becomes `FAILED`.
- When cleanup begins, its status becomes `CLEANUP_PENDING`.
- When cleanup is completed, its status becomes `CLEANED`.

Status changes must reflect the actual result of the corresponding operation.

The simulator must not mark an account as active before completing the required registration and verification processes.

The User Management module must update internal statuses in SQLite whenever relevant lifecycle events occur. GridX account statuses must be retrieved through supported GridX APIs and must not be directly modified by the simulator. The actual GridX status values and retrieval mechanism must be confirmed by inspecting the existing GridX implementation.

## 4. Status Transitions

The simulator must maintain valid status transitions to prevent simulated users from entering inconsistent states.

A user must not transition directly into an available state when registration, verification, or required validation has failed.

The following flow represents the expected internal status transitions:

```text
             CREATED
                 |
                 v
              PENDING
                 |
          +------+------+
          |             |
       Success        Failure
          |             |
          v             v
        ACTIVE        FAILED
          |
          v
        IN_USE
          |
          v
        ACTIVE
          |
          v
       INACTIVE
          |
          v
        ACTIVE
          |
          v
   CLEANUP_PENDING
          |
          v
       CLEANED
```

The diagram represents common transitions rather than an unrestricted sequence.

Additional transitions may be required when an account becomes unavailable, an execution fails, or cleanup is interrupted.

The simulator must define and validate permitted transitions before updating a user's internal status.

## 5. Status Validation

Before assigning a simulated user to an execution, the simulator must verify that its internal management status permits the requested operation.

For example:

- Only eligible `ACTIVE` users should be assigned to new executions.
- `IN_USE` users must not be assigned to conflicting executions.
- `PENDING` users must not participate in scenarios before verification is complete.
- `FAILED` users must not be reused automatically.
- `INACTIVE` users must not be selected until they become eligible again.
- `CLEANUP_PENDING` and `CLEANED` users must not be selected for new executions.

The simulator must also check the current GridX account status before making an assignment.

The simulator must also retrieve and validate the current GridX account status through the supported GridX APIs. An internally active user must not be considered eligible if the corresponding GridX account is suspended, disabled, or otherwise unsuitable for the requested scenario.

## 6. Status Tracking

The simulator must maintain the current status of every simulated user in its dedicated user management storage.

It should also record relevant status changes to support troubleshooting and execution tracking.

Status history may include:

- Previous status.
- New status.
- Date and time of the change.
- Reason for the change.
- Related simulation execution, when applicable.
- Operation or event that triggered the change.

This information will help identify registration failures, unexpected account states, assignment conflicts, and incomplete cleanup operations.

## 7. Expected Outcome

The User Status Management component will provide a consistent mechanism for tracking the internal availability and management state of simulated GridX accounts.

Other simulation modules will be able to determine whether a simulated user is eligible for registration, authentication, scenario participation, reuse, or cleanup without independently managing account statuses.
