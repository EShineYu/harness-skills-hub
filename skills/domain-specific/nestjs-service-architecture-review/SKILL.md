---
name: nestjs-service-architecture-review
description: Use when designing, refactoring, or reviewing NestJS modules, providers, controllers, dependency injection, pipes, guards, interceptors, testing, or service boundaries in Node.js backends.
---

# NestJS Service Architecture Review

Use this workflow for NestJS services:

1. Identify the NestJS version, module graph, transport style, runtime config, validation setup, and test commands.
2. Trace controllers, providers, modules, DTOs, guards, pipes, interceptors, filters, and external clients before changing boundaries.
3. Keep domain logic, transport adapters, persistence, validation, authorization, and observability concerns clearly separated.
4. Prefer narrow provider/module changes that match existing dependency injection and lifecycle patterns.
5. Check circular dependencies, request-scoped providers, async module configuration, exception mapping, and integration-test coverage.
6. Verify with focused unit or integration tests first, then run the service test/build target when shared modules changed.
7. Report changed boundaries, dependency graph risk, runtime config assumptions, and unverified integration paths.

Do not add a module or abstraction unless it removes concrete coupling or matches an existing NestJS pattern.
