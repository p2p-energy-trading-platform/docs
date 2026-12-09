# User Simulation – Requirements

**Project:** GridX – P2P Energy Trading Platform  
**Document:** User Simulation Requirements  
**Status:** Draft – Requirements to be validated  
**Version:** 1.0

---

## 1. Introduction

### 1.1 Purpose

The purpose of this document is to define the functional and non-functional requirements for the GridX User Simulation system.

The system will create and manage virtual users who perform realistic activities within the GridX Peer-to-Peer (P2P) Energy Trading Platform.

These virtual users will simulate the behaviour of actual platform participants, including energy producers, consumers, and prosumers.

The simulation should reproduce realistic platform activities, from user participation and smart meter energy generation to buying, selling, trading, and observing transaction outcomes.

The primary objective is to test and demonstrate the GridX platform using simulated participants without affecting real users, their accounts, wallet balances, transactions, or production data.

### 1.2 Background

GridX is a P2P energy trading platform that enables participants to trade electricity generated from distributed energy resources.

In a real-world environment, platform activity depends on registered users, smart meters, energy production, energy consumption, and trading demand.

However, during development, testing, and demonstrations, relying entirely on real participants is impractical.

A controlled simulation environment is therefore required to generate virtual participants and reproduce marketplace activities automatically.

The User Simulation system will act as an external participant in the GridX platform, interacting with the existing services through their supported interfaces.

### 1.3 Problem Statement

Testing the complete GridX energy marketplace requires multiple participants performing different activities simultaneously.

Manually creating users, registering smart meters, generating energy data, placing trading orders, and verifying transaction outcomes is time-consuming and difficult to reproduce consistently.

Additionally, using actual customer accounts for these activities introduces the risk of modifying real platform data.

The User Simulation system aims to solve these problems by providing an automated, configurable, and isolated environment for simulating realistic GridX participants and their activities.

---

## 2. Objectives

The main objectives of the User Simulation system are:

1. **Virtual Participant Creation:** Automatically create and manage simulated GridX participants.
2. **Realistic User Behaviour:** Reproduce activities performed by producers, consumers, and prosumers.
3. **Energy Activity Simulation:** Generate realistic energy production and consumption activities associated with simulated smart meters.
4. **Marketplace Simulation:** Simulate buying, selling, order matching, and trading activities.
5. **Service Integration:** Interact with existing GridX services through supported communication interfaces.
6. **Automated Execution:** Allow users to start, monitor, and stop simulations through a simple execution interface.
7. **Data Isolation:** Ensure simulated activities cannot affect real users or production data.
8. **Result Verification:** Collect simulation results to evaluate whether expected platform activities occurred successfully.
9. **Repeatability:** Support repeatable simulation scenarios for development, testing, and demonstrations.

---

## 3. Scope

### 3.1 In Scope

The initial scope includes the following capabilities.

| Area | Description |
|---|---|
| Virtual User Management | Create, identify, manage, and remove simulated participants. |
| User Roles | Support producer, consumer, and prosumer behaviour. |
| User Activity | Simulate participant actions and lifecycle activities. |
| Smart Meter Simulation | Associate virtual participants with simulated smart meters. |
| Energy Simulation | Generate energy production and consumption data. |
| Trading Simulation | Simulate buy orders, sell orders, and trading activities. |
| Service Integration | Communicate with relevant GridX services. |
| Simulation Control | Configure, start, monitor, and stop simulation runs. |
| Result Collection | Capture relevant activities, outcomes, and failures. |
| Reporting | Produce summaries of simulation execution and results. |
| Data Isolation | Separate simulation data and credentials from real platform data. |

### 3.2 Out of Scope

The following activities are not part of the initial implementation unless explicitly approved later.

- Replacing or rewriting existing GridX microservices.
- Reimplementing the GridX matching engine.
- Replacing the existing smart meter telemetry ingestion system.
- Generating actual electricity or controlling physical smart meters.
- Executing real financial transactions.
- Modifying production user accounts or wallet balances.
- Interacting with real electricity infrastructure.
- Implementing a real DEWA approval process.
- Building a general-purpose load-testing platform as a replacement for dedicated performance-testing tools.

The simulator should use existing GridX functionality wherever possible instead of duplicating business logic.

---

## 4. Simulated Participants

The simulation must support the main participant types involved in the GridX energy marketplace.

### 4.1 Producer

A producer is a participant who generates electricity and makes available excess energy for sale.

Expected simulated activities:

- Participate in the GridX platform.
- Have an associated simulated smart meter.
- Generate energy production data.
- Determine available energy for selling.
- Create sell orders.
- Monitor order and trade outcomes.
- Observe relevant wallet changes.

### 4.2 Consumer

A consumer is a participant who uses electricity and may purchase energy from other marketplace participants.

Expected simulated activities:

- Participate in the GridX platform.
- Have an associated simulated smart meter where required.
- Generate energy consumption data.
- Determine energy purchasing requirements.
- Create buy orders.
- Monitor order and trade outcomes.
- Observe relevant wallet changes.

### 4.3 Prosumer

A prosumer is a participant who both consumes and produces electricity.

Expected simulated activities:

- Generate energy consumption data.
- Generate energy production data.
- Calculate available surplus energy.
- Create buy orders when additional energy is required.
- Create sell orders when excess energy is available.
- Monitor trading activities and outcomes.

### 4.4 Participant Configuration

Each virtual participant should have an identifiable configuration containing relevant information such as:

- Simulation user identifier.
- Participant role.
- Associated smart meter identifier, where applicable.
- Initial simulation settings.
- Behaviour configuration.
- Simulation lifecycle status.

The exact user attributes and registration requirements must follow the existing GridX service contracts.

---

## 5. Functional Requirements

### FR-01: Simulation Configuration

The system shall allow an operator to define simulation parameters before execution.

Configuration should support:

- Number of virtual participants.
- Distribution of participant roles.
- Simulation duration.
- Simulation scenario.
- User behaviour settings.
- Energy generation and consumption parameters.
- Trading behaviour settings.
- Execution concurrency.

Default values and supported configuration ranges will be defined during implementation planning.

### FR-02: Virtual User Creation

The system shall automatically create virtual participants according to the configured simulation parameters.

Each virtual participant must have a unique simulation identity.

The system shall maintain the relationship between its internal simulation identity and the corresponding GridX identity, where a GridX account is created.

### FR-03: Virtual User Lifecycle Management

The system shall manage the lifecycle of simulated participants.

Expected lifecycle operations include:

- Creation.
- Initialization.
- Activation.
- Simulation participation.
- Deactivation.
- Cleanup where permitted.

The system shall track participant states and handle failures during lifecycle operations.

### FR-04: User Behaviour Simulation

The system shall reproduce configurable user activities based on participant roles.

Examples include:

- Producers generating and offering excess energy.
- Consumers requesting and purchasing energy.
- Prosumers switching between buying and selling based on energy availability.

User activities should be configurable rather than requiring changes to the simulator's source code for every scenario.

### FR-05: Smart Meter Association

The system shall support associating virtual participants with simulated smart meters.

The association process must follow the supported GridX smart meter registration and device management workflows.

Whether the simulator must execute the complete registration and approval lifecycle or use pre-provisioned simulated meters must be established during service integration analysis.

### FR-06: Energy Production and Consumption

The system shall generate simulated energy production and consumption activities.

The generated data should support configurable characteristics such as:

- Production capacity.
- Consumption demand.
- Energy generation patterns.
- Consumption patterns.
- Time-based variations.
- Energy availability.

The generated energy data must follow the data formats and validation rules expected by the relevant GridX services.

### FR-07: Trading Activity Simulation

The system shall allow simulated participants to participate in the GridX energy marketplace.

Expected activities include:

- Creating buy orders.
- Creating sell orders.
- Monitoring order status.
- Observing order matching.
- Identifying successful and unsuccessful trades.
- Monitoring relevant transaction outcomes.

Trading rules and matching decisions must remain the responsibility of the existing GridX trading services.

The simulator must not independently claim that a trade has occurred without verifying the relevant GridX result.

### FR-08: GridX Service Communication

The system shall communicate with the required GridX services through supported interfaces.

Potential integrations include:

- API Gateway.
- Authentication Service.
- IoT Ingestion and Dispatch.
- Smart Meter Registration.
- Order Service.
- Matching Engine.
- Billing and Wallet Service.
- Notification or event services, where required.

The actual integration list, API endpoints, RPC methods, authentication requirements, and event subscriptions must be confirmed by inspecting the corresponding service contracts.

### FR-09: Simulation Monitoring

The system shall provide visibility into simulation execution.

Monitoring should include:

- Simulation run status.
- Number of virtual users created.
- Number of active participants.
- Completed and failed activities.
- Energy activities generated.
- Orders submitted.
- Trades observed.
- Service communication failures.

### FR-10: Simulation Result Collection

The system shall collect relevant outcomes from simulated activities.

Collected information should support determining:

- Whether virtual users were created successfully.
- Whether expected energy activities were processed.
- Whether orders were accepted or rejected.
- Whether trades were successfully executed.
- Whether expected wallet outcomes were observed.
- Which operations failed and why.

### FR-11: Simulation Execution Control

The system shall support starting, monitoring, and stopping a simulation run.

The execution interface should make it possible to launch a configured simulation without manually triggering each participant's activity.

The preferred execution experience is a single command, with the exact command and options defined in the CLI planning document.

### FR-12: Cleanup

