# User Simulation – Simulation Engine Design

**Status:** Draft – Pending Repository and Architecture Validation  
**Version:** 1.0

## 1. Introduction

This document defines the proposed architecture and internal design of the GridX User Simulation Engine.

The Simulation Engine is the central component responsible for coordinating virtual GridX participants and executing realistic marketplace activities.

It connects the different simulation components, manages execution workflows, communicates with GridX services, monitors simulation progress, and collects execution results.

An important requirement is autonomous execution. After the operator starts the simulator using a single command, the engine should automatically manage the complete simulation lifecycle without requiring manual intervention.

The engine must also ensure that all simulation activities remain isolated from real users, wallets, transactions, and production data.

This document focuses on the internal architecture, component responsibilities, execution lifecycle, communication patterns, and failure-handling strategy.

## 2. Design Objectives

The Simulation Engine should satisfy the following objectives:

| Objective | Description |
|---|---|
| Autonomous execution | Execute complete simulation scenarios after a single start command |
| Modular architecture | Separate simulation responsibilities into independent components |
| Workflow coordination | Coordinate participant, meter, energy, and trading activities |
| GridX integration | Communicate with existing GridX services through supported interfaces |
| Concurrency | Execute multiple virtual participant activities simultaneously |
| Configurability | Support different simulation scenarios through configuration |
| Fault tolerance | Handle temporary service failures and unsuccessful operations |
| Observability | Track simulation progress, events, and execution results |
| Isolation | Prevent simulation activities from affecting production data |
| Extensibility | Allow new participant behaviours and simulation capabilities to be added |

## 3. High-Level Architecture

The proposed architecture separates the Simulation Engine into a central orchestrator and specialized components.

The orchestrator manages the overall execution lifecycle. Individual components perform specific simulation responsibilities.

### 3.1 Architecture Overview

```text
                  Operator
                     |
                     v
              Simulation CLI
                     |
                     v
           Simulation Orchestrator
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
  Configuration  Environment   Execution
    Manager       Validator     Controller
       |             |             |
       +-------------+-------------+
                     |
                     v
             Simulation Engine
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
 Virtual User   Behaviour      Smart Meter
  Manager       Simulator       Simulator
       |             |             |
       +-------------+-------------+
                     |
                     v
              Energy Simulator
                     |
                     v
              Trading Simulator
                     |
                     v
              GridX Integration Layer
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
   HTTP APIs       gRPC         MQTT / Events
       |             |             |
       +-------------+-------------+
                     |
                     v
                GridX Services
                     |
       +-------------+-------------+
       |             |             |
       v             v             v
  API Gateway    IoT Ingestion   Other Services
       |             |             |
       v             v             v
   Auth / User   Kafka / IoT    Orders / Matching
                                / Wallet
                     |
                     v
           Monitoring and Reporting
```

*This is a logical architecture. Actual communication paths must be confirmed against existing GridX service contracts and repository implementations.*

### 3.2 Main Architectural Components

| Component | Responsibility |
|---|---|
| Simulation CLI | Provides the command used to start and control the simulation |
| Simulation Orchestrator | Coordinates the complete simulation lifecycle |
| Configuration Manager | Loads and validates simulation settings |
| Environment Validator | Verifies environment isolation and safety |
| Execution Controller | Controls simulation start, progress, completion, and shutdown |
| Virtual User Manager | Creates and manages virtual participants |
| Behaviour Simulator | Determines participant activities and behaviour |
| Smart Meter Simulator | Generates smart-meter activities and telemetry |
| Energy Simulator | Models energy production and consumption |
| Trading Simulator | Coordinates buy and sell activities |
| GridX Integration Layer | Handles communication with GridX services |
| Monitoring Component | Tracks execution progress and errors |
| Reporting Component | Collects results and generates reports |
| Cleanup Manager | Safely handles simulation-created resources |

## 4. Simulation CLI

The Simulation CLI provides the entry point for executing the User Simulation system.

The operator should not need to start individual simulation components manually.

### 4.1 Execution Command

The proposed command is:

```bash
task simulate
```

When executed, the command should start the Simulation Engine and initiate its autonomous execution lifecycle.

Additional commands may be introduced for configuration validation or administrative operations.

For example:

```bash
task simulate
task simulate-validate
task simulate-status
```

These are proposed commands, not confirmed Taskfile targets.

### 4.2 CLI Responsibilities

- Load the selected simulation configuration.
- Initialize the Simulation Orchestrator.
- Display execution information.
- Report startup failures.
- Handle graceful termination signals.
- Return an appropriate process exit status after completion.

The CLI should remain simple. Simulation business logic should be implemented in the engine rather than inside command handlers.

## 5. Simulation Orchestrator

The Simulation Orchestrator is the central coordination component.

It manages the execution sequence and ensures that all required components operate in the correct order.

### 5.1 Responsibilities

1. Initialize the simulation environment.
2. Load and validate configuration.
3. Verify the target environment is safe.
4. Check required GridX service availability.
5. Initialize simulation components.
6. Create virtual participants.
7. Coordinate participant behaviours.
8. Start smart-meter and energy activities.
9. Coordinate marketplace trading activities.
10. Monitor execution progress.
11. Handle failures and termination.
12. Collect final results.
13. Generate the execution report.
14. Initiate safe cleanup.

### 5.2 Orchestration Strategy

The orchestrator should use a controlled execution workflow rather than allowing every component to operate independently.

For example:

```text
Simulation Started
        |
        v
Environment Validated
        |
        v
Required Services Ready
        |
        v
Virtual Participants Created
        |
        v
Smart Meters Associated
        |
        v
Energy Activities Started
        |
        v
Trading Activities Started
        |
        v
Simulation Monitoring
        |
        v
Execution Completed
        |
        v
Results Collected
        |
        v
Cleanup
        |
        v
Simulation Stopped
```

Some activities may execute concurrently after their prerequisites are satisfied.

For example, energy production and consumption can occur across multiple participants simultaneously. Trading activities can begin when the required energy and marketplace conditions are met.

The orchestrator must coordinate dependencies without unnecessarily forcing every activity to execute sequentially.

## 6. Simulation Configuration Manager

The Configuration Manager defines how a simulation run should behave.

It allows operators to change simulation settings without modifying the application code.

### 6.1 Configuration Responsibilities

- Load simulation configuration files.
- Validate required configuration values.
- Define participant quantities and participant types.
- Configure simulation duration.
- Define participant behaviour profiles.
- Configure energy generation and consumption parameters.
- Configure trading behaviour.
- Define execution limits.
- Configure reporting and cleanup policies.

### 6.2 Example Configuration

The following is an illustrative configuration. Values and field names must be finalized during implementation.

```yaml
simulation:
  name: gridx-marketplace-simulation
  duration: 60m
  seed: 12345

environment:
  target: development
  api_base_url: http://localhost:8000
  grpc_enabled: true

participants:
  producers: 20
  consumers: 50
  prosumers: 30

smart_meters:
  enabled: true
  telemetry_interval: 5s

energy:
  production_enabled: true
  consumption_enabled: true

trading:
  enabled: true
  automatic_execution: true

execution:
  concurrency: 20
  retry_limit: 3

reporting:
  enabled: true
  output_directory: ./reports

cleanup:
  enabled: true
```

Configuration values must be validated before simulation execution begins.

Sensitive information, including credentials and tokens, must be supplied through secure environment configuration or an appropriate secrets-management mechanism rather than committed to configuration files.

## 7. Virtual User Manager

The Virtual User Manager is responsible for creating and managing the simulated GridX participants.

It provides the participant identities used by the other simulation components.

### 7.1 Participant Types

The initial implementation should support:

| Participant type | Responsibility |
|---|---|
| Producer | Generates energy and offers available energy for sale |
| Consumer | Consumes energy and purchases energy from the marketplace |
| Prosumer | Both generates and consumes energy and can participate in buying and selling |

### 7.2 Responsibilities

- Generate unique simulation participant identities.
- Create virtual participants through the supported GridX interfaces.
- Manage authentication credentials or tokens.
- Maintain participant information during execution.
- Associate participants with their simulation roles.
- Track participant creation and execution status.
- Maintain relationships between participants and their smart meters.

### 7.3 Participant Lifecycle

```text
Participant Defined
        |
        v
Participant Created
        |
        v
Authentication Completed
        |
        v
Smart Meter Associated
        |
        v
Simulation Active
        |
        v
Simulation Completed
        |
        v
Participant Retained or Cleaned Up
```

The participant lifecycle must follow the actual GridX registration and authentication requirements.

The simulator must not assume that creating a virtual participant automatically creates an approved GridX account or activates a smart meter.

## 8. Behaviour Simulator

The Behaviour Simulator determines how virtual participants behave during a simulation.

Its purpose is to make simulation activities represent realistic marketplace participation rather than generating identical requests at fixed intervals.

### 8.1 Behaviour Responsibilities

- Select participant activities.
- Apply participant-specific behaviour profiles.
- Determine when activities should occur.
- Coordinate actions with the Energy and Trading Simulators.
- Introduce configurable variation into participant activities.
- Track the current activity state of each participant.

### 8.2 Example Behaviour Profiles

| Profile | Example behaviour |
|---|---|
| Producer | Generates energy and periodically offers surplus energy for sale |
| Consumer | Consumes energy and purchases energy when required |
| Prosumer | Generates and consumes energy and trades surplus energy |
| Inactive participant | Remains inactive for a configured period |
| Variable participant | Changes production, consumption, or trading activity over time |

Behaviour profiles should be configurable so that different simulation scenarios can be executed without changing the underlying engine.

## 9. Smart Meter and Energy Simulation

The Smart Meter Simulator and Energy Simulator are responsible for representing the energy activities of virtual GridX participants.

### 9.1 Smart Meter Simulator

The Smart Meter Simulator manages simulated meter activity.

Responsibilities include:

- Associate virtual participants with simulated meters.
- Generate meter readings.
- Maintain meter-specific simulation state.
- Generate telemetry at configured intervals.
- Communicate telemetry through the supported GridX ingestion interfaces.
- Track successful and failed telemetry submissions.

The existing `iot-simulation` repository must be investigated before implementing these capabilities independently.

If it already provides suitable telemetry generation, the User Simulation Engine should reuse or integrate with it rather than duplicate the same functionality.

### 9.2 Energy Simulator

The Energy Simulator models the energy activities associated with virtual participants.

It should support:

- Energy production.
- Energy consumption.
- Available energy calculation.
- Surplus energy calculation.
- Energy usage variation.
- Time-based energy activity.

For example:

```text
Producer
   |
   v
Energy Generated
   |
   v
Available Energy Calculated
   |
   v
Energy Offered for Sale
```

```text
Consumer
   |
   v
Energy Consumption
   |
   v
Energy Requirement Calculated
   |
   v
Energy Purchase Initiated
```

The simulator must use energy units and validation rules compatible with GridX.

## 10. Trading Simulator

The Trading Simulator coordinates the marketplace activities of virtual participants.

It interacts with the existing GridX trading services rather than implementing a separate marketplace or matching engine.

### 10.1 Responsibilities

- Determine when participants should buy or sell energy.
- Calculate simulated buy and sell quantities.
- Submit orders through supported GridX interfaces.
- Track order status.
- Observe matching and trade execution results.
- Collect relevant wallet outcomes.
- Record unsuccessful trading operations.

### 10.2 Trading Workflow

```text
Virtual Participant
        |
        v
Behaviour Simulator
        |
        v
Trading Decision
        |
        v
Buy / Sell Order Created
        |
        v
GridX Order Service
        |
        v
Matching Engine
        |
        v
Trade Result
        |
        v
Wallet Service
        |
        v
Simulation Result Recorded
```

The Matching Engine and Wallet Service remain responsible for their existing GridX business logic.

The Simulation Engine only initiates activities and observes their outcomes through supported interfaces.

## 11. GridX Integration Layer

The GridX Integration Layer provides a consistent communication interface between the Simulation Engine and existing GridX services.

This layer prevents individual simulation components from implementing their own unrelated communication logic.

### 11.1 Communication Methods

| Communication method | Potential responsibility |
|---|---|
| HTTP / REST | Participant operations, authentication, and trading APIs exposed through the API Gateway |
| gRPC | Communication with services exposing gRPC interfaces |
| MQTT | Smart-meter telemetry communication where supported |
| Kafka | Event consumption or observation where authorized and required |
| WebSocket | Receiving real-time updates where supported |

Not every communication method needs to be implemented in the initial version.

The actual interfaces must be confirmed by inspecting existing GridX service definitions and repository implementations.

### 11.2 Integration Responsibilities

- Manage communication with GridX services.
- Reuse existing API and gRPC contracts.
- Handle authentication and authorization requirements.
- Apply request timeouts.
- Handle unsuccessful responses.
- Implement controlled retries for recoverable failures.
- Record integration errors.
- Prevent duplicate operations where retrying could create duplicate business actions.

### 11.3 Service Integration Boundaries

The Simulation Engine should not directly modify internal databases belonging to GridX services.

Business operations should be performed through supported APIs, gRPC methods, or other approved service interfaces.

Any test-data preparation or cleanup mechanism that requires direct database access must be separately authorized and designed for the isolated simulation environment.

## 12. Monitoring and Execution State

The Monitoring Component tracks the status and progress of the simulation.

### 12.1 Monitoring Responsibilities

- Track simulation execution status.
- Count created virtual participants.
- Track successful and unsuccessful operations.
- Monitor telemetry submission.
- Track buy and sell orders.
- Observe trade outcomes.
- Record service communication errors.
- Track execution duration and resource consumption.

### 12.2 Simulation Execution States

The simulation engine should maintain an explicit execution state.

| State | Meaning |
|---|---|
| INITIALIZING | Loading configuration and preparing components |
| VALIDATING | Checking environment and required services |
| READY | Prepared to begin simulation |
| RUNNING | Executing simulation activities |
| STOPPING | Gracefully stopping active activities |
| COMPLETED | Simulation finished successfully |
| FAILED | Simulation terminated because of an unrecoverable failure |
| CANCELLED | Simulation stopped through an explicit cancellation request |

State transitions must be controlled by the orchestrator.

The engine should distinguish between a completed simulation containing some failed participant operations and a simulation that itself failed to complete.

## 13. Reporting Component

The Reporting Component collects the results produced during simulation execution.

It provides an overview of what happened during a simulation run.

### 13.1 Reporting Responsibilities

- Record simulation start and completion times.
- Report participant creation results.
- Report smart-meter activity.
- Summarize energy production and consumption.
- Summarize submitted buy and sell orders.
- Report matched and unmatched orders.
- Summarize relevant trade and wallet outcomes.
- Report errors and unsuccessful operations.
- Provide execution performance metrics.

### 13.2 Example Report

```text
GridX User Simulation Report
----------------------------

Simulation Status: COMPLETED
Duration: 60 minutes

Participants:
  Producers: 20
  Consumers: 50
  Prosumers: 30

Energy Activities:
  Production Operations: 1200
  Consumption Operations: 2500

Trading Activities:
  Buy Orders: 450
  Sell Orders: 380
  Matched Orders: 310

Execution:
  Successful Operations: 95%
  Failed Operations: 5%

Errors:
  Recorded Failures: 25

Cleanup:
  Status: COMPLETED
```

The values above are illustrative only.

Reports should be generated using collected execution data rather than manually estimated or assumed values.

## 14. Cleanup Manager

The Cleanup Manager is responsible for safely handling resources created by a simulation run.

### 14.1 Responsibilities

- Identify simulation-created resources.
- Track resources that require cleanup.
- Remove eligible simulation data using approved mechanisms.
- Avoid deleting resources that do not belong to the current simulation.
- Record cleanup successes and failures.
- Preserve required execution reports.

### 14.2 Cleanup Strategy

Cleanup must be controlled through configuration.

Depending on the simulation scenario, data may need to be retained for analysis rather than removed immediately.

The cleanup process must only operate on resources that the current simulation is authorized to manage.

The simulator must never perform broad cleanup operations against shared or production resources.

## 15. Execution Lifecycle

The complete execution lifecycle describes how the components work together.

### 15.1 Startup Phase

1. Operator executes the simulation command.
2. CLI starts the Simulation Orchestrator.
3. Configuration Manager loads and validates settings.
4. Environment Validator verifies the target environment.
5. Integration Layer checks required GridX services.
6. Simulation components are initialized.

### 15.2 Simulation Phase

1. Virtual User Manager creates configured participants.
2. Participants are authenticated through supported interfaces.
3. Smart meters are associated with eligible participants.
4. Behaviour Simulator determines participant activities.
5. Energy Simulator generates production and consumption activities.
6. Smart Meter Simulator generates telemetry.
7. Trading Simulator submits buying and selling activities.
8. GridX services process the corresponding operations.
9. Monitoring Component records execution progress.

### 15.3 Completion Phase

1. The orchestrator determines that the configured simulation has finished.
2. Active simulation activities are stopped.
3. Outstanding results are collected where possible.
4. Reporting Component generates the final report.
5. Cleanup Manager executes the configured cleanup policy.
6. The orchestrator records the final execution state.
7. The CLI exits with an appropriate status.

## 16. Concurrency and Execution Management

The Simulation Engine must support multiple virtual participants operating simultaneously.

Concurrency should be controlled to prevent the simulator from overwhelming GridX services.

### 16.1 Concurrency Responsibilities

- Execute independent participant activities concurrently.
- Respect dependencies between participant workflows.
- Apply configurable concurrency limits.
- Control request rates.
- Avoid uncontrolled task creation.
- Track active simulation tasks.
- Stop and await active tasks during graceful shutdown.

### 16.2 Execution Model

The initial implementation may use an asynchronous task-based execution model.

For example:

```text
Simulation Orchestrator
          |
          v
    Task Scheduler
          |
    +-----+-----+
    |     |     |
    v     v     v
  User  User  User
  Task  Task  Task
    |     |     |
    v     v     v
 Energy Energy Energy
    |     |     |
    +-----+-----+
          |
          v
    GridX Integration
```

The execution model should be selected based on the actual workload and measured resource requirements.

Additional worker processes or specialized Go components may be introduced if telemetry generation or other workloads require them.

## 17. Error Handling and Recovery

The Simulation Engine must handle failures without losing track of the overall simulation state.

### 17.1 Failure Categories

| Failure category | Example | Proposed handling |
|---|---|---|
| Configuration failure | Invalid simulation settings | Stop before execution |
| Environment failure | Production target detected | Fail closed and stop |
| Service availability failure | Required GridX service unavailable | Retry readiness check within a configured limit |
| Authentication failure | Virtual participant authentication rejected | Record failure and apply the configured policy |
| API failure | Request returns an error | Apply controlled retry where safe |
| gRPC failure | Service unavailable or deadline exceeded | Apply controlled retry where safe |
| Telemetry failure | Meter data submission fails | Record failure and apply the telemetry recovery policy |
| Trading failure | Order rejected or not matched | Record the actual outcome without treating every rejection as an engine failure |
| Cleanup failure | Resource removal unsuccessful | Record failure and report remaining resources |

### 17.2 Retry Strategy

Retries must be limited and configurable.

The engine should distinguish between:

- Temporary failures that may recover.
- Permanent validation or business-rule failures.
- Operations that are unsafe to repeat without idempotency protection.

The engine must not blindly retry operations that could create duplicate participants, orders, or financial transactions.

### 17.3 Graceful Shutdown

When a termination signal is received, the engine should:

1. Stop scheduling new activities.
2. Request active simulation tasks to stop.
3. Wait for in-progress operations within a configured shutdown period.
4. Collect available execution results.
5. Generate an incomplete or cancelled report where appropriate.
6. Execute permitted cleanup.
7. Record the final execution state.

## 18. Security and Simulation Isolation

Isolation is a mandatory architectural requirement.

The Simulation Engine must operate only against an explicitly approved non-production environment.

### 18.1 Isolation Responsibilities

- Validate the configured target environment before execution.
- Use simulation-specific participant identities.
- Use dedicated simulation credentials.
- Prevent access to production user accounts.
- Prevent real wallet and financial transaction operations.
- Use mock or sandbox integrations for external systems where appropriate.
- Restrict cleanup to simulation-created resources.
- Stop execution if environment safety cannot be established.

A participant naming convention alone is not sufficient to provide isolation.

The environment must enforce appropriate separation through credentials, permissions, service configuration, and data boundaries.

## 19. Proposed Internal Project Structure

The following is a proposed structure for the Simulation Engine implementation.

```text
user-simulation/
|
├── cmd/
│   └── simulate/
│       └── index.ts
│
├── src/
│   |
│   ├── orchestrator/
│   │   ├── simulation-orchestrator.ts
│   │   └── execution-controller.ts
│   │
│   ├── config/
│   │   ├── config-loader.ts
│   │   └── config-validator.ts
│   │
│   ├── environment/
│   │   └── environment-validator.ts
│   │
│   ├── participants/
│   │   ├── virtual-user-manager.ts
│   │   └── participant-types.ts
│   │
│   ├── behaviour/
│   │   └── behaviour-simulator.ts
│   │
│   ├── smart-meter/
│   │   └── smart-meter-simulator.ts
│   │
│   ├── energy/
│   │   └── energy-simulator.ts
│   │
│   ├── trading/
│   │   └── trading-simulator.ts
│   │
│   ├── integrations/
│   │   ├── http/
│   │   ├── grpc/
│   │   ├── mqtt/
│   │   └── events/
│   │
│   ├── monitoring/
│   │   └── simulation-monitor.ts
│   │
│   ├── reporting/
│   │   └── report-generator.ts
│   │
│   ├── cleanup/
│   │   └── cleanup-manager.ts
│   │
│   └── common/
│       ├── logger.ts
│       ├── errors.ts
│       └── types.ts
│
├── config/
│   └── simulation.example.yaml
│
├── reports/
│
├── tests/
│
├── Taskfile.yml
├── package.json
├── tsconfig.json
└── README.md
```

This structure is illustrative. The final directory structure should be adjusted after inspecting the existing repository and determining whether some responsibilities already exist in `iot-simulation`.

## 20. Design Decisions and Open Questions

The following decisions require validation before implementation.

1. Should the Simulation Engine run independently, or should it orchestrate the startup of required GridX services?
2. Should existing `iot-simulation` functionality be integrated directly or controlled as a separate process?
3. Which GridX operations are available through the API Gateway, and which require direct gRPC integration?
4. Which events should be consumed from Kafka or WebSocket connections?
5. How should simulation-created participants and related resources be isolated?
6. What concurrency limits are required for the initial implementation?
7. Should execution results be stored locally, in a database, or both?
8. Should the simulator support multiple simultaneous simulation runs?
9. What is the approved cleanup strategy for participants, meters, orders, and related records?
10. Which services and external integrations require mocks or sandbox environments?

## 21. Related Documents

- `01-user-simulation-requirements.md`
- `02-technology-selection.md`
- `04-virtual-user-management.md`
- `05-user-behaviour-simulation.md`
- `06-smart-meter-and-energy-simulation.md`
- `07-energy-trading-simulation.md`
- `08-gridx-service-integration.md`
- `09-simulation-data-isolation.md`
- `10-concurrency-and-scalability.md`
- `11-simulation-configuration-and-cli.md`
- `12-testing-and-validation.md`
- `13-execution-and-reporting.md`

## 22. Conclusion

The GridX Simulation Engine is designed as a modular orchestration system responsible for coordinating the complete lifecycle of virtual marketplace participants.

The Simulation Orchestrator manages execution, while specialized components handle participant management, behaviour modelling, smart-meter activities, energy simulation, trading, service integration, monitoring, reporting, and cleanup.

The proposed architecture uses Node.js with TypeScript as the provisional orchestration technology while allowing existing Go-based simulation capabilities to be reused where appropriate.

The final architecture must be validated against the existing GridX repositories, service contracts, and integration requirements.

The primary objective is to provide a reliable and autonomous simulation system that can be started with a single command and execute complete GridX marketplace scenarios without manual intervention.