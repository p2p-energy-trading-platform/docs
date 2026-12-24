---
connie-title: User Simulation - Multi-User Management
---

# 07 – Multi-User Management

## 1. Overview

Multi-User Management defines how the GridX User Simulation application manages multiple simulated GridX accounts within a single simulation execution.

The simulator must support scenarios involving multiple independent users who participate in the same business workflow.

Each simulated user must represent a separate GridX account with its own identity, credentials, account information, authentication session, and execution assignments.

The simulator must maintain the relationship between each simulated user and the activities assigned to that user.

## 2. Multiple User Creation and Retrieval

The simulator must be capable of retrieving the required number of pre-provisioned simulated users from SQLite. Before assigning accounts, it must verify their availability and validate their actual GridX account statuses through the supported GridX APIs.

Before creating new accounts, it should search for suitable existing accounts that satisfy the scenario requirements.

The required number of users may vary depending on the scenario.

For example:

- A basic authentication scenario may require one simulated user.
- A buyer-seller trading scenario may require two simulated users.
- A market activity scenario may require multiple buyers and sellers.
- A large-scale simulation may require hundreds or thousands of simulated users.

The simulator must manage these accounts independently while coordinating their participation within the same execution.

## 3. Scenario Role Assignment

The simulator must support assigning simulated users to specific roles within a scenario.

A scenario may define roles such as:

- Buyer.
- Seller.
- Energy producer.
- Energy consumer.
- Other supported GridX user roles.

The simulator must ensure that each selected account satisfies the requirements of its assigned role.

Scenario roles must be distinguished from actual GridX account roles.

A scenario role describes the user's responsibility within a particular simulation scenario, while the GridX role represents the role assigned to the actual platform account.

The simulator must not assume that assigning a scenario role automatically changes the user's GridX permissions.

## 4. Buyer-Seller Example

Consider a trading scenario involving two simulated users:

- **User A – Seller:** Creates a sell order to offer energy.
- **User B – Buyer:** Creates a buy order to purchase energy.

Both users must authenticate independently and perform their operations through their own GridX accounts.

The simulator must maintain the relationship between each user and their assigned activities.

For example:

```text
              Trading Scenario
                     |
              Simulation Execution
                     |
              +------+------+
              |             |
              v             v
          User A         User B
          Seller          Buyer
              |             |
              v             v
        Authenticate   Authenticate
              |             |
              v             v
        Create Sell     Create Buy
           Order          Order
              |             |
              +------+------+
                     |
                     v
               Trading Flow
```

The simulator must ensure that the seller's activities are performed using the seller's account and the buyer's activities are performed using the buyer's account.

## 5. User Assignment Management

The simulator must maintain the assignment of simulated users to their respective scenarios and executions.

Assignment information should include:

- Simulation User ID.
- GridX User ID.
- Simulation execution ID.
- Assigned scenario role.
- Assignment date and time.
- Assignment status.
- Release date and time.

This information must allow the simulator to identify which execution is currently using each account.

An account must not be assigned to conflicting executions simultaneously.

The simulator must also ensure that user assignments are released when their corresponding executions are completed or terminated.

## 6. Independent User Management

Each simulated user must maintain an independent account identity and authentication session.

The simulator must ensure that:

- Each user has a unique Simulation User ID.
- Each user is associated with the correct GridX User ID.
- Each user uses their own authentication credentials.
- Authentication tokens are not shared between users.
- Account operations are performed using the correct user identity.
- Activities are associated with the correct account.
- One user's failure does not incorrectly modify another user's account state.

The simulator must not accidentally use one account as multiple independent user identities within a scenario.

## 7. Concurrent User Execution

The simulator must support multiple simulated users performing activities concurrently when required by a scenario.

For example, multiple buyers may submit buy orders while multiple sellers submit sell orders during the same simulation execution.

The simulator must coordinate these activities without creating conflicting user assignments or authentication sessions.

It should consider:

- Independent account assignments.
- Concurrent authentication requests.
- Independent user sessions.
- Concurrent scenario activities.
- Account assignment conflicts.
- Execution-level coordination.
- Failure handling for individual users.

Concurrency management must not compromise account isolation or the correctness of simulation results.

## 8. User Release

When a simulation execution completes, the simulator must release the accounts assigned to that execution.

The release process must:

- Confirm that the account is no longer participating in an active operation.
- Remove the completed execution assignment.
- Update the user's usage information.
- Update the internal management status.
- Make the account eligible for future reuse when appropriate.

Accounts must not be released prematurely while their activities are still in progress.

## 9. Expected Outcome

The Multi-User Management component will allow the simulator to coordinate multiple independent GridX accounts within a single simulation execution.

It will support scenarios involving multiple buyers, sellers, and other supported user roles while maintaining correct account identities, authentication sessions, assignments, and execution relationships.
