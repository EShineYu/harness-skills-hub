---
name: zustand-state-management
description: Use when designing, reviewing, debugging, or migrating Zustand stores, selectors, middleware, persistence, subscriptions, or React state integration.
---

# Zustand State Management

Use this workflow for Zustand state:

1. Identify each store's owner, consumers, state lifetime, initialization path, and boundary with server state, routing state, and component-local state.
2. Model actions as explicit state transitions; keep derived values out of persisted state unless there is a documented consistency need.
3. Review selectors and equality behavior for unnecessary renders, stale closures, subscription cleanup, and accidental whole-store reads.
4. Treat middleware as part of the contract: verify persist keys, versions, migrations, partialization, hydration states, and devtools exposure.
5. Test initialization, reset, concurrent actions, persistence migration, and the user-visible flow that consumes the changed state.

Do not turn a server-data cache or an unrelated global singleton into a Zustand store without explaining ownership and invalidation.
