---
name: authjs-authentication-flow-review
description: Use when implementing, debugging, or reviewing Auth.js and NextAuth.js authentication flows, including providers, callbacks, session strategy, JWT contents, adapters, middleware, redirects, CSRF, and deployment environment variables.
---

# Auth.js Authentication Flow Review

Use this workflow for Auth.js and NextAuth.js work:

1. Identify the Auth.js or NextAuth.js version, framework integration, providers, adapter, session strategy, callbacks, middleware, and deployment runtime.
2. Trace sign-in, callback, session read, refresh, sign-out, and redirect paths before changing auth code.
3. Separate provider configuration, cookie policy, CSRF, callback logic, JWT shape, database adapter behavior, and route protection.
4. Keep secrets server-only, avoid logging tokens, and verify environment-specific URLs and trust-host settings.
5. Prefer narrow callback and middleware changes over replacing the authentication stack.
6. Validate with a real sign-in or the smallest available integration test when auth behavior changes.
7. Report changed claims, session fields, redirects, cookie behavior, and any remaining provider-console setup required.

Do not invent provider credentials or assume callback URLs are configured outside the repository.
