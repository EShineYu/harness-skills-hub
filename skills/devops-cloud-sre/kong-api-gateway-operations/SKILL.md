---
name: kong-api-gateway-operations
description: Use when designing, reviewing, or operating Kong Gateway services, routes, upstreams, plugins, consumers, policies, and configuration promotion.
---

# Kong API Gateway Operations

1. Map public and internal entry points to Services, Routes, Upstreams, targets, plugins, consumers, and owning teams before changing gateway configuration.
2. Define route matching, methods, hosts, paths, strip-path behavior, timeouts, retries, and upstream health semantics explicitly; check for overlap with existing routes.
3. Apply authentication, authorization, rate limiting, CORS, request transformation, logging, and observability controls at the narrowest reusable boundary.
4. Keep declarative configuration and environment-specific secrets separate; validate configuration syntax and a representative request matrix before promotion.
5. Release through a controlled gateway or workspace, observe gateway and upstream error rates, latency, and rejection behavior, then retain a tested rollback version.
6. Report affected routes, policy changes, compatibility impact, validation requests and responses with sensitive data redacted, telemetry, and rollback readiness.

Never log, commit, or paste consumer credentials, admin API tokens, upstream authorization headers, or unredacted production traffic.
