---
name: fastify-service-development
description: Use when designing, refactoring, or reviewing Fastify services, plugins, routes, schemas, hooks, decorators, serialization, error handling, or tests.
---

# Fastify Service Development

Use this workflow for Fastify services:

1. Identify the Fastify version, plugin tree, route registration order, runtime configuration, schema compiler, logging setup, and test commands.
2. Trace a request through plugins, hooks, decorators, validation, handlers, serializers, error handlers, and downstream clients before changing a boundary.
3. Model request, response, and error contracts with schemas; keep serialization intentional and avoid exposing internal fields by default.
4. Respect plugin encapsulation, decorator scope, hook lifecycle, async error propagation, and registration dependencies.
5. Keep authentication, authorization, rate limits, observability, and configuration at explicit boundaries instead of implicit handler conventions.
6. Verify focused paths with `fastify.inject` or the project test harness, then run the narrowest integration or build check that covers shared plugins.
7. Report route-contract changes, plugin ordering assumptions, configuration requirements, and unverified network integrations.

Do not bypass validation or register global hooks to patch a local route defect without checking the resulting service-wide behavior.
