---
name: infisical-secret-management
description: Use when designing, reviewing, debugging, or operating Infisical projects, environments, machine identities, secret injection, access controls, secret sync, rotation, and audit trails.
---

# Infisical Secret Management

1. Identify the project, environment, secret paths, owning team, workload identity, deployment path, rotation requirements, and regulated-data boundary before changing access or values.
2. Use short-lived machine identity authentication and narrowly scoped access controls; separate human, CI, runtime, and break-glass privileges.
3. Inject secrets at the intended runtime boundary without persisting values in source control, command history, process output, artifacts, or application logs.
4. Make secret sync, renewal, rotation, revocation, approvals, and audit-log retention explicit; account for downstream cache and rollback behavior.
5. Validate with a non-production identity and an intentionally denied access path, then confirm the workload receives only the required metadata and values.

Do not display, copy, rotate, revoke, or delete secrets, identities, or access policies without explicit authorization and a verified recovery plan.
