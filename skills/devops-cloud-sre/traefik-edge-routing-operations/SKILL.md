---
name: traefik-edge-routing-operations
description: Use when designing, reviewing, debugging, or operating Traefik reverse-proxy routing, providers, middleware, TLS, ingress, and observability.
---

# Traefik Edge Routing Operations

1. Map entrypoints, routers, rules, services, providers, middleware order, TLS options, and trust boundaries before changing traffic flow.
2. Keep dynamic configuration and secrets scoped to the owning provider; validate file, Docker, Kubernetes, or Gateway API sources without mixing environments.
3. Make forwarding headers, retries, timeouts, load-balancing, health checks, certificate renewal, and access-log redaction explicit.
4. Reproduce routing failures with the same host, path, scheme, entrypoint, provider snapshot, and upstream response; inspect dashboard and metrics safely.
5. Validate changes with representative HTTP/TLS probes, staged configuration, rollback-ready versioning, and least-privilege dashboard/API exposure.

Do not expose the dashboard publicly by default, trust forwarded headers from untrusted networks, or reload unvalidated routing configuration in production.
