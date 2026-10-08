---
name: better-auth-application-authentication
description: Use when implementing, reviewing, testing, or migrating application authentication, sessions, plugins, and authorization boundaries with Better Auth.
---

# Better Auth Application Authentication

1. Identify supported sign-in methods, account-linking rules, session lifetime, tenant boundaries, roles, and sensitive actions before changing authentication code.
2. Keep secrets server-side, rotate compromised credentials, and use secure cookie, CSRF, redirect, origin, and callback policies appropriate to the deployment.
3. Validate authorization in the server-side business operation, not only in the client or route guard.
4. Treat identity-provider claims, headers, and callback parameters as untrusted until verified; log security events without storing tokens or secrets.
5. Test login, logout, expired/revoked sessions, account linking, callback failures, unauthorized access, and privilege transitions.
6. Document migration and rollback paths before changing production identity or session schemas.

Do not infer authorization from successful authentication.
