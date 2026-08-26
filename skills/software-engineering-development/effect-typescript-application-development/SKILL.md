---
name: effect-typescript-application-development
description: Use when designing, refactoring, or reviewing Effect-TS applications with typed errors, dependency layers, concurrency, and testable effects.
---

# Effect-TS Application Development

Use this workflow for Effect-TS code:

1. Model success values, expected failures, defects, resources, and cancellation explicitly in the Effect type.
2. Keep domain logic pure where practical; provide infrastructure through small, composable Layers with clear ownership and scopes.
3. Choose sequential, parallel, or racing combinators deliberately and define bounded concurrency, timeouts, retries, and interruption behavior.
4. Preserve structured logging, tracing, and typed context across boundaries; avoid leaking secrets in error causes.
5. Test success, typed failure, resource cleanup, interruption, and dependency substitution with deterministic test layers.
6. Report inferred contracts, runtime assumptions, evidence from tests, and any unhandled defects or unsafe escapes.

Do not erase useful error types with blanket catches or unchecked casts.
