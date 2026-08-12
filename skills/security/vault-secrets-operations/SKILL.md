---
name: vault-secrets-operations
description: Use when reviewing, designing, debugging, or operating HashiCorp Vault integrations, including authentication methods, policies, secret engines, leases, renewal, rotation, audit devices, and application configuration.
---

# Vault Secrets Operations

Use this workflow for Vault work:

1. Identify the Vault address, namespace, environment, auth method, application identity, secret engine, mount path, policy boundary, and ownership before making changes.
2. Trace how the application authenticates, fetches secrets, renews or rotates leases, handles expiration, and prevents secret values from entering logs or configuration files.
3. Apply least privilege to policies, token TTLs, bound claims, network reachability, and secret-engine capabilities; distinguish read, list, update, delete, and sudo permissions.
4. Review HA, seal and recovery procedures, audit logging, backup expectations, and the rollback path before changing mounts, auth roles, policies, or rotation settings.
5. Validate with a non-production or narrowly scoped identity first, then report only metadata, paths, TTL behavior, policy effects, and unverified failure modes.

Do not reveal, copy, rotate, revoke, or delete secrets, tokens, leases, keys, policies, or mounts without explicit authorization.
