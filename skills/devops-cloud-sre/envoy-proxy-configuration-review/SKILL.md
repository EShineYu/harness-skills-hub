---
name: envoy-proxy-configuration-review
description: Use when designing, reviewing, validating, or troubleshooting Envoy edge, service, or middle-proxy configuration, routing, filters, upstreams, and rollout behavior.
---

# Envoy Proxy Configuration Review

Use this workflow for Envoy changes:

1. Establish the deployment role, Envoy version, bootstrap source, static versus xDS configuration, listeners, clusters, routes, and current traffic path before editing YAML.
2. Trace request matching through listener filters, network filters, HTTP connection manager, virtual hosts, routes, retries, timeouts, circuit breakers, and upstream health checks; make precedence explicit.
3. Treat filter order, header mutation, identity propagation, TLS/mTLS, RBAC, rate limiting, and local replies as security-sensitive behavior; document the intended failure mode.
4. Validate the rendered configuration and inspect the relevant admin/config dump or staged instance before rollout; use progressive traffic exposure and keep a tested rollback configuration.
5. Report the changed listeners, routes, clusters, request outcomes, retry and timeout budget, telemetry signals, and assumptions about the control plane and upstream readiness.

Do not expose Envoy's admin interface publicly, disable certificate verification merely to restore traffic, or make broad route and header changes without validating their downstream authorization effects.
