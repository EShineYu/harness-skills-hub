---
name: keycloak-identity-access-management
description: Use when designing, reviewing, debugging, or operating Keycloak realms, clients, roles, groups, identity providers, authentication flows, tokens, federation, and authorization policies.
---

# Keycloak Identity and Access Management

Use this workflow for Keycloak work:

1. Identify the Keycloak version, realm, client type, environment, issuer URL, authentication flow, identity provider, user federation, and ownership boundary before changing configuration.
2. Trace each login or service-to-service flow from redirect or credential exchange through client authentication, scopes, mappers, roles, token claims, session policy, and application authorization.
3. Apply least privilege to roles, groups, client scopes, service accounts, redirect URIs, web origins, token lifetimes, and administrative access.
4. Review migration and upgrade behavior, realm export handling, signing keys, rotation, audit events, logout, account recovery, and rollback before modifying production identity settings.
5. Verify with a non-production realm or narrowly scoped test client, including success, denied access, expired token, and redirect validation cases.
6. Report broad redirect patterns, excessive token claims, confused role ownership, untested federation behavior, and signing-key dependencies separately.

Do not create users, reset credentials, grant roles, rotate keys, or alter authentication flows without explicit authorization.
