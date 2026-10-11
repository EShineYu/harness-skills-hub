---
name: authelia-sso-access-management
description: Use when designing, reviewing, or operating Authelia SSO, MFA, access-control rules, identity backends, sessions, OIDC clients, and reverse-proxy integration.
---

# Authelia SSO and Access Management

1. Map protected resources, reverse proxy, identity backend, user groups, access rules, session cookies, MFA policy, OIDC clients, and administrator boundaries.
2. Apply default-deny and least privilege; keep bypass, one-factor, two-factor, recovery, and break-glass paths explicit and separately reviewed.
3. Validate issuer, redirect URIs, cookie domains, trusted proxies, CSRF/session settings, signing keys, rate limits, and logout behavior against each relying party.
4. Test allow, deny, expired-session, missing-MFA, inactive-user, recovery, and proxy-failure paths with non-production identities and redacted logs.
5. Report the changed trust boundary, policy decision, tested identities, audit evidence, secret rotation impact, and rollback path.

Never expose passwords, TOTP seeds, recovery codes, client secrets, session cookies, bearer tokens, or private keys.
