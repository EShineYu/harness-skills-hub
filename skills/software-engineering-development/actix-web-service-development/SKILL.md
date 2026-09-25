---
name: actix-web-service-development
description: Use when designing, implementing, reviewing, or debugging Actix Web services, handlers, extractors, application state, middleware, errors, routing, and production HTTP behavior.
---

# Actix Web Service Development

Build and review Actix Web services around explicit HTTP contracts:

1. Identify routes, extractors, response types, shared state, middleware order, authentication boundaries, and error mapping.
2. Keep validation and authorization at clear boundaries; distinguish malformed input, domain failures, and infrastructure errors.
3. Check worker/runtime configuration, blocking operations, data ownership, connection pools, streaming, and graceful shutdown.
4. Review middleware side effects, headers, status codes, body limits, timeouts, tracing, and request correlation.
5. Verify with focused `cargo check`, `cargo test`, Actix test utilities, and real HTTP integration tests where contracts or concurrency matter.
6. Report compatibility risks, behavior changes, untested deployment settings, and remaining security or performance gaps.

Do not treat a handler that passes the happy-path test as production-ready service behavior.
