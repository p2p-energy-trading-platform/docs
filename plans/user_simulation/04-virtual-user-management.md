# GridX User Simulation – Virtual User Management

**Status:** Draft – Pending Repository and Architecture Validation  
**Version:** 1.0

## 1. Introduction

This document defines the proposed design for Virtual User Management within the GridX User Simulation system.

The Virtual User Manager is responsible for creating, identifying, organizing, and managing virtual participants that interact with the GridX marketplace.

These participants represent simulated GridX users who perform activities such as energy production, energy consumption, buying energy, and selling surplus energy.

The system should support different participant types and manage their identities throughout the complete simulation lifecycle.

An important requirement is autonomous participant management. After the operator starts the simulation, the engine should automatically provision the required virtual participants, initialize their simulation identities, and coordinate their activities without requiring manual account creation.

All virtual participants must belong to an isolated simulation environment. They must not interfere with real GridX users, accounts, wallets, or financial transactions.

This document focuses on participant types, identity management, participant creation, lifecycle management, smart-meter association, authentication, and simulation resource tracking.

## 2. Objectives

The Virtual User Manager should satisfy the following objectives:

| Objective | Description |
|---|---|
| Participant creation | Automatically create the required virtual participants |
| Participant classification | Support producers, consumers, and prosumers |
| Identity management | Assign unique identities to simulated participants |
| Authentication | Manage authentication credentials or tokens where required |
| Lifecycle management | Track participant states throughout a simulation |
| Meter association | Associate eligible participants with simulated smart meters |
| Configuration support | Define participant quantities and properties through configuration |
| Isolation | Ensure participants belong to the approved simulation environment |
| Traceability | Track which simulation run created and manages each participant |
| Extensibility | Support additional participant types and properties in the future |

## 3. Virtual Participant Overview

A virtual participant is a simulated user that represents an individual participant in the GridX energy marketplace.

Each participant has an identity, a participant type, simulation-specific configuration, and an execution state.

The participant interacts with GridX services through the Simulation Engine.

### 3.1 Participant Types

The initial implementation should support three primary participant types.

| Participant type | Description | Main activities |
|---|---|---|
| Producer | Generates energy and offers surplus energy for sale | Energy production and selling |
| Consumer | Consumes energy and purchases energy when required | Energy consumption and buying |
| Prosumer | Both generates and consumes energy | Energy production, consumption, buying, and selling |

### 3.2 Producer

A Producer represents a GridX participant who generates energy and makes available surplus energy for marketplace trading.

Example activities:

1. Register as a virtual participant.
2. Associate with an eligible smart meter.
3. Generate simulated energy.
4. Calculate available energy.
5. Offer surplus energy for sale.
6. Track submitted orders and trade outcomes.

### 3.3 Consumer

A Consumer represents a GridX participant who requires energy to support simulated consumption activities.

Example activities:

1. Register as a virtual participant.
2. Associate with an eligible smart meter.
3. Generate simulated consumption requirements.
4. Calculate the required energy quantity.
5. Submit buy orders when appropriate.
6. Track order and trade outcomes.

### 3.4 Prosumer

A Prosumer represents a participant who both generates and consumes energy.

Example activities:

1. Register as a virtual participant.
2. Associate with an eligible smart meter.
3. Generate and consume simulated energy.
4. Calculate the remaining available energy.
5. Buy energy when additional energy is required.
6. Sell energy when production exceeds consumption.

The actual participant capabilities must follow the GridX account, device, and marketplace rules.

## 4. Virtual User Manager Architecture

The Virtual User Manager is a component of the main Simulation Engine.

It coordinates participant creation and maintains the information required by other simulation components.

### 4.1 Component Overview

```text
             Simulation Orchestrator
                       |
                       v
              Virtual User Manager
                       |
        +--------------+--------------+
        |              |              |
        v              v              v
 Participant       Identity       Lifecycle
  Factory          Manager        Manager
        |              |              |
        +--------------+--------------+
                       |
                       v
              Participant Registry
                       |
          +------------+------------+
          |                         |
          v                         v
   Authentication Manager    Meter Association
          |                         |
          +------------+------------+
                       |
                       v
               GridX Integration
                       |
                       v
                 GridX Services
```

### 4.2 Component Responsibilities

| Component | Responsibility |
|---|---|
| Participant Factory | Creates participant definitions based on simulation configuration |
| Identity Manager | Generates and maintains simulation-specific participant identifiers |
| Lifecycle Manager | Tracks participant creation, activation, and completion states |
| Participant Registry | Maintains participant information during execution |
| Authentication Manager | Handles participant authentication and token management |
| Meter Association Manager | Tracks relationships between participants and smart meters |

These are logical responsibilities. They do not necessarily need to become separate classes or services during implementation.

## 5. Participant Configuration

The Virtual User Manager should obtain participant requirements from the simulation configuration.

This allows different simulation scenarios to create different participant populations without changing application code.

### 5.1 Example Configuration

The following configuration is illustrative.

```yaml
participants:
  enabled: true

  producers:
    count: 20

  consumers:
    count: 50

  prosumers:
    count: 30

  identity:
    prefix: SIM
    unique_per_run: true

  lifecycle:
    automatic_creation: true
    automatic_cleanup: false
```

The final configuration structure must be aligned with the Configuration Manager defined in Document 03 and Document 11.

### 5.2 Configuration Responsibilities

The Virtual User Manager should:

- Read participant quantities from the validated configuration.
- Determine the required participant types.
- Generate participant definitions.
- Validate participant properties.
- Prevent invalid or duplicate simulation identities.
- Prepare participants for creation through supported GridX interfaces.

The participant count must respect configured environment limits and the capacity of the GridX services.

## 6. Participant Identity Management

Each virtual participant requires a unique identity so that its activities can be tracked independently.

The Identity Manager is responsible for generating and maintaining these identities.

### 6.1 Identity Requirements

Participant identities should:

- Be unique within the relevant GridX identity system.
- Be distinguishable from simulation metadata.
- Be associated with a specific simulation run.
- Avoid collisions with existing users.
- Support traceability during execution.
- Follow the actual GridX identity and registration requirements.

### 6.2 Simulation Identification

Each simulation execution should have a unique Simulation Run ID.

For example:

```text
Simulation Run:
  run-2026-001

Virtual Participants:
  SIM-001
  SIM-002
  SIM-003
  SIM-004
```

These identifiers are illustrative.

The Simulation Run ID should be associated with every participant managed by the simulator.

A participant record may contain:

| Field | Description |
|---|---|
| simulationRunId | Identifies the simulation execution |
| simulationParticipantId | Identifies the participant within the simulator |
| gridxUserId | Actual GridX user identifier, when successfully created |
| participantType | Producer, consumer, or prosumer |
| lifecycleState | Current participant lifecycle state |
| smartMeterId | Associated smart-meter identifier, if available |
| createdAt | Participant creation timestamp |

The `simulationParticipantId` and `gridxUserId` must be treated as different identifiers.

A simulator-generated identifier does not automatically represent a valid GridX account.

### 6.3 Identity Mapping

The Virtual User Manager should maintain a mapping between simulation identities and actual GridX identities.

```text
Simulation Participant ID
          |
          v
     SIM-001
          |
          v
   GridX User Creation
          |
          v
     GridX User ID
          |
          v
  Participant Registry
```

The mapping allows the simulator to use stable internal participant references while interacting with GridX services using the identifiers required by their APIs.

The mapping must be retained for the duration of the simulation and according to the configured reporting and cleanup policies.

## 7. Participant Creation and Provisioning

The Virtual User Manager is responsible for preparing and creating the required virtual participants.

Participant creation must follow the actual GridX account registration and authentication workflow.

### 7.1 Participant Creation Workflow

```text
Simulation Configuration Loaded
              |
              v
      Participant Quantities
              |
              v
      Participant Definitions
              |
              v
       Identity Generated
              |
              v
      GridX Registration API
              |
              v
      Registration Result
              |
       +------+------+
       |             |
       v             v
    Success        Failure
       |             |
       v             v
 GridX User ID    Error Recorded
       |
       v
 Participant Registry
       |
       v
 Authentication
       |
       v
 Participant Ready
```

### 7.2 Creation Responsibilities

For each participant, the manager should:

1. Generate a simulation-specific participant identity.
2. Determine the participant type.
3. Prepare the required registration information.
4. Submit the registration request through an approved GridX interface.
5. Process the registration response.
6. Store the returned GridX user identifier.
7. Complete the required authentication process.
8. Update the participant lifecycle state.
9. Record any unsuccessful operation.

### 7.3 Registration Considerations

The simulator must not assume that a successful registration request means that a participant is immediately eligible to trade.

GridX may require additional operations such as:

- Email or identity verification.
- KYC approval.
- Account activation.
- Smart-meter registration.
- DEWA approval.
- Wallet initialization.

The actual requirements must be established by inspecting the existing GridX repositories and service contracts.

The Virtual User Manager should only mark a participant as ready for a particular activity when the required GridX conditions have been satisfied.

### 7.4 Bulk Participant Creation

The simulator may need to create many participants during one execution.

Participant creation should therefore support controlled concurrent provisioning.

For example:

```text
Required Participants: 100

       Participant Manager
                |
                v
         Creation Scheduler
                |
       +--------+--------+
       |        |        |
       v        v        v
     Batch 1  Batch 2  Batch 3
       |        |        |
       v        v        v
    GridX API GridX API GridX API
       |        |        |
       +--------+--------+
                |
                v
       Creation Results
                |
                v
       Participant Registry
```

The number of concurrent creation requests must be configurable and limited to avoid overloading GridX services.

## 8. Authentication and Credential Management

Virtual participants may require authentication before interacting with protected GridX APIs.

The Authentication Manager handles the authentication information required by the simulator.

### 8.1 Responsibilities

- Authenticate virtual participants through approved GridX authentication interfaces.
- Obtain authentication tokens where required.
- Associate tokens with the correct participant.
- Track token expiration.
- Refresh or reacquire tokens when supported.
- Handle authentication failures.
- Prevent credentials from appearing in logs or reports.

### 8.2 Authentication Flow

```text
Virtual Participant
        |
        v
Authentication Manager
        |
        v
GridX Authentication Service
        |
        v
Authentication Result
        |
   +----+----+
   |         |
   v         v
Success    Failure
   |         |
   v         v
Token      Error Recorded
Stored
   |
   v
Authenticated Participant
```

### 8.3 Credential Isolation

The simulator should use dedicated simulation credentials.

Credentials must be:

- Restricted to the approved simulation environment.
- Stored outside source code.
- Supplied through secure environment configuration or secrets management.
- Protected from accidental logging.
- Revocable when no longer required.

The simulator must not use real users' passwords, tokens, or production credentials.

The final authentication mechanism must follow the existing GridX authentication implementation.

## 9. Participant Registry

The Participant Registry maintains the runtime information associated with virtual participants.

It allows different simulation components to retrieve participant information without repeatedly recreating or requesting the same data.

### 9.1 Registry Responsibilities

- Store participant information during execution.
- Maintain simulation-to-GridX identity mappings.
- Track participant types and lifecycle states.
- Maintain smart-meter associations.
- Provide participant lookup operations.
- Track authentication status.
- Record participant creation and update timestamps.

### 9.2 Example Participant Record

```json
{
  "simulationRunId": "run-2026-001",
  "simulationParticipantId": "SIM-001",
  "gridxUserId": "gridx-user-reference",
  "participantType": "producer",
  "lifecycleState": "ACTIVE",
  "smartMeterId": "meter-reference",
  "authenticationStatus": "AUTHENTICATED"
}
```

This is an illustrative runtime record. Actual GridX identifiers and fields must come from the implemented service contracts.

### 9.3 Registry Storage

The initial implementation may maintain the registry in application memory if participant information only needs to exist during a single simulation process.

Persistent storage may be introduced if the system requires:

- Recovery after process failure.
- Resuming interrupted simulations.
- Sharing participant mappings across worker processes.
- Managing multiple concurrent simulation runs.
- Retaining execution information between runs.

The storage mechanism should be selected after evaluating the required recovery and scalability behaviour.

The simulator should not write directly into GridX service databases to maintain its internal participant registry.

## 10. Smart Meter Association

Virtual participants that perform energy-related activities may require associated smart meters.

The Virtual User Manager coordinates participant-to-meter relationships with the Smart Meter Simulator.

### 10.1 Association Responsibilities

- Identify participants requiring smart meters.
- Request or obtain eligible simulated meter identities.
- Associate meters with the correct participants.
- Track meter association results.
- Prevent unintended duplicate associations.
- Record unsuccessful association operations.

### 10.2 Association Workflow

```text
Virtual Participant Created
            |
            v
    Meter Required?
            |
       +----+----+
       |         |
      Yes        No
       |         |
       v         v
 Meter Assignment Continue Without
       |          Meter
       v
 GridX Meter Registration
       |
       v
 Registration / Approval Result
       |
       v
 Association Recorded
       |
       v
 Participant Ready for
 Meter-Dependent Activities
```

The actual smart-meter registration process may require device registration, verification, and external approval.

The simulator must not assume that a meter is operational immediately after an association request.

The existing `iot-simulation` repository and `iot-ingestion-dispatch` service must be inspected to identify which meter operations are already supported.

## 11. Participant Lifecycle Management

Each participant should have a controlled lifecycle.

The Lifecycle Manager tracks the current state of every virtual participant.

### 11.1 Proposed Lifecycle States

| State | Meaning |
|---|---|
| DEFINED | Participant definition has been prepared |
| CREATING | Participant creation is in progress |
| CREATED | GridX participant creation succeeded |
| AUTHENTICATING | Authentication is in progress |
| AUTHENTICATED | Authentication succeeded |
| CONFIGURING | Required participant configuration is in progress |
| ACTIVE | Participant is ready for its configured simulation activities |
| INACTIVE | Participant is temporarily not performing activities |
| FAILED | Participant initialization or a required operation failed |
| COMPLETED | Participant simulation activities have finished |
| CLEANED_UP | Eligible simulation resources have been cleaned up |

These are proposed simulator states. They must not be confused with actual GridX account, KYC, or meter-registration statuses.

### 11.2 Lifecycle Workflow

```text
DEFINED
   |
   v
CREATING
   |
   v
CREATED
   |
   v
AUTHENTICATING
   |
   v
AUTHENTICATED
   |
   v
CONFIGURING
   |
   v
ACTIVE
   |
   v
COMPLETED
   |
   v
CLEANED_UP
```

A participant may transition to `FAILED` when an unrecoverable initialization error occurs.

A temporarily inactive participant may transition between `ACTIVE` and `INACTIVE` according to its configured behaviour.

### 11.3 Lifecycle Responsibilities

The Lifecycle Manager should:

- Validate allowed participant state transitions.
- Update participant states after successful operations.
- Record failure reasons.
- Prevent activities from starting for unready participants.
- Notify relevant simulation components when participant states change.
- Track participant completion and cleanup status.

## 12. Participant Behaviour Integration

The Virtual User Manager provides participant information to the Behaviour Simulator.

The Behaviour Simulator uses the participant type and configured properties to determine appropriate activities.

### 12.1 Integration Example

```text
Virtual User Manager
          |
          v
    Participant Registry
          |
          v
    Behaviour Simulator
          |
     +----+----+
     |    |    |
     v    v    v
 Producer Consumer Prosumer
 Behaviour Behaviour Behaviour
     |    |    |
     +----+----+
          |
          v
    Energy / Trading
      Simulators
```

The Virtual User Manager should not implement energy calculations or trading decisions.

Those responsibilities belong to the Energy Simulator and Trading Simulator respectively.

Its responsibility is to provide valid participant identities, types, configuration, and lifecycle information.

## 13. Failure Handling and Recovery

Participant provisioning and management may encounter different types of failures.

The Virtual User Manager must record these failures and apply controlled recovery policies.

### 13.1 Failure Categories

| Failure | Example | Proposed handling |
|---|---|---|
| Identity generation failure | Duplicate simulation identifier | Generate a new identifier or stop the affected operation |
| Registration failure | GridX rejects participant creation | Record the response and apply the configured policy |
| Authentication failure | Invalid credentials or rejected login | Record failure and prevent protected activities |
| Meter association failure | Meter registration unsuccessful | Keep participant unavailable for meter-dependent activities |
| Service failure | GridX registration service unavailable | Retry within configured limits where safe |
| Duplicate participant | Existing identity or account conflict | Verify the existing mapping before taking further action |
| Registry failure | Participant information cannot be stored | Stop affected workflows to avoid losing identity mappings |

### 13.2 Retry Considerations

Retries must be implemented carefully.

For example, if a participant creation request times out, the simulator may not know whether GridX successfully created the participant.

Sending the same request again could create duplicate accounts.

Before retrying a creation operation, the simulator should use an approved idempotency mechanism or verify the result through a supported lookup operation.

### 13.3 Partial Provisioning

The simulator should support a defined policy for partial participant creation.

For example, if 100 participants are requested but only 95 are successfully created, the system should:

1. Record the successful and unsuccessful participants.
2. Identify the reasons for failures.
3. Apply the configured partial-provisioning policy.
4. Continue only if the required execution conditions are satisfied.
5. Include the actual participant counts in the final report.

The simulator must not silently treat failed participant creation as successful.

## 14. Participant Cleanup and Resource Ownership

The Virtual User Manager must track the resources created for each simulation participant.

This information allows the Cleanup Manager to identify resources belonging to a particular simulation run.

### 14.1 Resource Tracking

For each participant, the simulator may need to track:

- Simulation participant identity.
- GridX user identifier.
- Associated smart-meter identifier.
- Authentication session information.
- Simulation-created orders.
- Other resources created specifically for the participant.

The actual resource list depends on the GridX service integration design.

### 14.2 Cleanup Responsibilities

- Identify resources created by the current simulation run.
- Provide resource ownership information to the Cleanup Manager.
- Avoid removing resources belonging to other simulation runs.
- Follow the approved cleanup policy.
- Record cleanup results.

Participant deletion must not be assumed to be supported by GridX.

If an account cannot safely be deleted, it may need to be retained as an isolated simulation account for later reuse or administrative cleanup.

The cleanup strategy must be validated against actual GridX capabilities.

## 15. Concurrency and Participant Management

The Virtual User Manager must support creating and managing multiple participants efficiently.

However, participant creation should not produce unlimited concurrent requests.

### 15.1 Concurrency Requirements

- Support controlled concurrent participant creation.
- Maintain unique identities across concurrent operations.
- Prevent conflicting participant updates.
- Track individual provisioning results.
- Apply configurable request limits.
- Avoid creating duplicate resources during retries.

### 15.2 Example

If the configuration requests 100 virtual participants, the manager may divide creation into controlled batches.

```text
Total Participants: 100
Concurrency Limit: 10

Batch 1: Participants 1–10
Batch 2: Participants 11–20
Batch 3: Participants 21–30
...
Batch 10: Participants 91–100
```

The actual concurrency limit should be selected through testing against the available GridX environment.

The Virtual User Manager should use the shared concurrency controls provided by the Simulation Engine rather than introducing an independent, uncontrolled request scheduler.

## 16. Security and Isolation

Virtual participant management must operate within the approved simulation environment.

### 16.1 Isolation Requirements

- Use dedicated simulation participant accounts.
- Use simulation-specific credentials.
- Maintain simulation run ownership information.
- Prevent access to production user identities.
- Restrict participant operations to approved environments.
- Prevent unauthorized account or meter modifications.
- Ensure cleanup only affects resources owned by the relevant simulation run.

### 16.2 Ownership Identification

Every simulation-created resource should be traceable to its originating simulation run wherever supported.

For example:

```text
Simulation Run: run-2026-001
        |
        +-- SIM-001
        |     |
        |     +-- GridX User
        |     +-- Smart Meter
        |     +-- Simulation Orders
        |
        +-- SIM-002
        |     |
        |     +-- GridX User
        |     +-- Smart Meter
        |     +-- Simulation Orders
        |
        +-- SIM-003
              |
              +-- GridX User
              +-- Smart Meter
              +-- Simulation Orders
```

The simulator must not rely solely on participant naming conventions to establish ownership.

Isolation must also be enforced through environment boundaries, credentials, permissions, and approved service operations.

## 17. Proposed Internal Project Structure

The following structure is proposed for the Virtual User Management component.

```text
src/
|
├── participants/
│   |
│   ├── virtual-user-manager.ts
│   ├── participant-factory.ts
│   ├── participant-types.ts
│   ├── participant-registry.ts
│   |
│   ├── identity/
│   │   └── identity-manager.ts
│   |
│   ├── lifecycle/
│   │   └── lifecycle-manager.ts
│   |
│   ├── authentication/
│   │   └── authentication-manager.ts
│   |
│   └── meter-association/
│       └── meter-association-manager.ts
```

This is a logical component structure. The final implementation may combine related responsibilities into fewer modules.

The implementation must also reuse the common configuration, logging, integration, and error-handling components defined by the main Simulation Engine.

## 18. Testing and Validation Considerations

The Virtual User Manager should be tested independently and as part of the complete simulation workflow.

### 18.1 Unit Testing

Unit tests should cover:

- Participant definition generation.
- Participant type validation.
- Simulation identity generation.
- Duplicate identity prevention.
- Participant registry operations.
- Lifecycle state transitions.
- Participant configuration validation.
- Resource ownership tracking.

### 18.2 Integration Testing

Integration tests should validate:

- Participant creation through supported GridX interfaces.
- Authentication of simulation participants.
- Participant identity mapping.
- Smart-meter association.
- Participant lifecycle updates.
- Handling of rejected registration requests.
- Handling of duplicate creation attempts.
- Controlled concurrent participant provisioning.

### 18.3 Isolation Testing

Isolation tests should verify:

- The simulator rejects production environment configuration.
- Simulation credentials cannot access unauthorized resources.
- Participant identities are separated from real-user identities.
- Cleanup cannot affect resources owned by other simulation runs.
- Failed provisioning does not result in uncontrolled duplicate resources.

Tests must use a dedicated non-production environment or appropriate service mocks.

## 19. Design Decisions and Open Questions

The following questions must be resolved before implementation.

1. Which GridX API or service is responsible for creating new user accounts?
2. Does the current authentication service support automated registration and authentication for simulation users?
3. Which registration, KYC, and approval steps must be completed before a participant can trade?
4. Can simulation accounts be created through an automated provisioning workflow?
5. Should participants be created for every simulation run or reused across runs?
6. How should simulation participant identities map to actual GridX user identifiers?
7. What is the supported mechanism for associating smart meters with virtual participants?
8. Should participant mappings be stored in memory or persisted for recovery?
9. What is the approved strategy for handling partially created participants?
10. Which GridX resources can be safely deleted, retained, or reused after a simulation?
11. What participant creation concurrency limits are supported by the GridX environment?

These decisions must be validated by inspecting the existing `auth-service`, `api-gateway`, `iot-ingestion-dispatch`, `iot-simulation`, and relevant registration and trading service implementations.

## 20. Related Documents

- `01-user-simulation-requirements.md`
- `02-technology-selection.md`
- `03-simulation-engine-design.md`
- `05-user-behaviour-simulation.md`
- `06-smart-meter-and-energy-simulation.md`
- `07-energy-trading-simulation.md`
- `08-gridx-service-integration.md`
- `09-simulation-data-isolation.md`
- `10-concurrency-and-scalability.md`
- `11-simulation-configuration-and-cli.md`
- `12-testing-and-validation.md`
- `13-execution-and-reporting.md`

## 21. Conclusion

The Virtual User Manager is responsible for creating and maintaining the virtual participants required by the GridX User Simulation system.

It manages participant identities, provisioning, authentication, lifecycle states, smart-meter associations, and simulation resource ownership.

By separating participant management from behaviour modelling, energy simulation, and trading operations, the system can maintain a modular architecture while supporting different participant types and simulation scenarios.

The proposed implementation uses Node.js with TypeScript as part of the main Simulation Engine.

The final design must be validated against existing GridX account registration, authentication, meter registration, and service integration capabilities.

The primary objective is to ensure that virtual participants can be created and managed autonomously, safely, and consistently throughout the complete GridX marketplace simulation lifecycle.