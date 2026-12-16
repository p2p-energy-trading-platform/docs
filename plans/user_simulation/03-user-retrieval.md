---
connie-title: User Simulation - User Retrieval
---

# 03 – User Retrieval

## 1. Overview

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

