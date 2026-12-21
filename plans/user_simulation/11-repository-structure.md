---
connie-title: User Simulation - Repository Structure
---

# 11 – User Simulation Repository Structure

## 1. Overview

This document defines the proposed folder structure of the GridX User Simulation repository based on the project requirements and planned application components.

## 2. Proposed Repository Structure

```text
p2p-energy-trading-platform-user-simulation/
├── README.md
├── AGENTS.md
├── LICENSE
├── mise.toml
├── package.json
├── tsconfig.json
├── tsconfig.release.json
├── tsconfig.vitest.json
├── .editorconfig
├── .node-version
├── .oxfmtrc.json
├── .oxlintrc.json
│
├── __tests__/
│   ├── vitest.config.ts
│   ├── unit/
│   ├── integration/
│   └── e2e/
│
├── src/
│   ├── app.ts
│   ├── main.ts
│   │
│   ├── config/
│   │   └── index.ts
│   │
│   ├── infrastructure/
│   │   ├── database/
│   │   │   ├── database.ts
│   │   │   └── migrations/
│   │   │       └── 001_create_simulated_users.sql
│   │   └── runtime/
│   │       └── runtime-state.ts
│   │
│   ├── integrations/
│   │   └── gridx/
│   │       ├── gridx.client.ts
│   │       └── gridx.types.ts
│   │
│   ├── logger/
│   │   └── index.ts
│   │
│   ├── modules/
│   │   ├── users/
│   │   │   ├── user.repository.ts
│   │   │   ├── user.service.ts
│   │   │   ├── user.status.ts
│   │   │   ├── user.types.ts
│   │   │   ├── user.validator.ts
│   │   │   ├── user.factory.ts
│   │   │   ├── retrieval/
│   │   │   ├── reuse/
│   │   │   ├── status/
│   │   │   ├── lifecycle/
│   │   │   ├── assignment/
│   │   │   ├── credentials/
│   │   │   └── cleanup/
│   │   │
│   │   ├── scenarios/
│   │   ├── executions/
│   │   └── reporting/
│   │
│   └── types/
│       └── index.ts
│
└── .github/
    └── workflows/
        ├── ci.yml
        └── nodejs.yml
```

## 3. Important Design Considerations

- **User Provisioning:** Initial GridX account provisioning is handled by a dedicated Taskfile command and script in `gridx-workspace`, not by the simulator at runtime.
- **User Retrieval and Reuse:** The simulator retrieves pre-provisioned accounts from SQLite and manages their reuse.
- **Account Validation:** GridX account information and authentication are handled through supported GridX APIs.
- **Storage:** SQLite provides persistent storage, while in-memory state supports frequently accessed runtime information.
- **Credential Management:** Credentials and authentication tokens are handled securely and independently for each simulated user.
- **Multi-User Management:** User assignments and execution relationships are managed independently.
- **Cleanup:** Simulator-owned records and GridX accounts are managed according to the approved cleanup process.

## 4. Expected Outcome

The repository structure will provide a modular foundation for implementing the planned User Simulation components while maintaining separation between user management, GridX integrations, infrastructure, scenario execution, and reporting.
