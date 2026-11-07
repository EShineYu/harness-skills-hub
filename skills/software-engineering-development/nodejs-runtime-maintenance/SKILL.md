---
name: nodejs-runtime-maintenance
description: Use when maintaining Node.js services or tooling, including module formats, dependency upgrades, runtime flags, streams, workers, diagnostics, and production operations.
---

# Node.js Runtime Maintenance

1. Establish the supported Node.js versions, package manager, module format (ESM/CommonJS), entry points, and production startup/shutdown contract.
2. Trace asynchronous control flow, streams, timers, workers, child processes, and error propagation; make cancellation and backpressure explicit.
3. Review dependency and lockfile changes, permission-sensitive configuration, environment handling, memory/CPU limits, and observability hooks.
4. Validate with the repository's formatter, linter, type checker, unit/integration tests, and a representative production-like process signal or health check.
5. Document runtime flags, compatibility assumptions, migration risks, and any behavior that requires a specific Node.js release or operating system.
