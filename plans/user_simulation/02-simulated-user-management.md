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

## 3. User Provisioning

Simulated GridX accounts must be provisioned through a dedicated setup process in `gridx-workspace` rather than registered directly by the simulator.

A `Taskfile` command must execute a script that creates the required records in the GridX Auth Service database and User Simulation SQLite database.

The provisioning process must:

- Generate unique synthetic user information.
- Create the required GridX account records using the existing Auth Service requirements.
- Create the corresponding simulated user records in SQLite.
- Maintain the relationship between Simulation User ID and GridX User ID.
- Ensure provisioned accounts are distinguishable from real users.

The simulator must retrieve these pre-provisioned accounts and authenticate them through the existing GridX Login API.

The provisioning process must handle failures and avoid creating duplicate or inconsistent records.
