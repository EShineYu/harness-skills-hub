---
name: react-application-development
description: Use when designing, implementing, reviewing, or debugging React applications, components, hooks, state ownership, effects, rendering behavior, or client and server boundaries.
---

# React Application Development

Build React features around explicit UI and state contracts:

1. Identify the user workflow, component boundaries, state ownership, data flow, and client/server boundary.
2. Keep rendering declarative; use stable keys, predictable controlled or uncontrolled inputs, and derived state instead of duplicated state.
3. Treat effects as synchronization with external systems. Check dependencies, cleanup, race conditions, and whether an effect can be removed.
4. Review loading, error, empty, optimistic, and retry states together with the happy path.
5. Prefer native browser behavior and simple composition before adding context, memoization, or custom abstractions.
6. Verify with the project's lint, typecheck, tests, and a real browser workflow when available; report compatibility and rendering risks.

Do not treat a component that renders the happy path as a complete application feature.
