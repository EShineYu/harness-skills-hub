---
name: apisix-api-gateway-operations
description: Use when designing, configuring, troubleshooting, or reviewing Apache APISIX API gateway routes, plugins, upstreams, and policies.
---

# Apache APISIX API Gateway Operations

Operate APISIX with clear control- and data-plane boundaries:

1. Map the APISIX version, deployment mode, etcd/control plane, routes, upstreams, consumers, plugins, certificates, and ownership before changing configuration.
2. Validate declarative or Admin API changes against the versioned schema; keep route matching, priorities, hosts, paths, methods, and plugin ordering explicit.
3. Review authentication, TLS, rate limits, request size, CORS, logging, metrics, and admin API exposure before enabling traffic.
4. Test success, auth failures, timeouts, retries, circuit breaking, canaries, websocket or gRPC paths, and rollback behavior with representative fixtures.
5. Check configuration drift and observability after rollout, record the exact change, and keep a tested recovery path for etcd or gateway failure.

Never expose the Admin API or weaken access controls to make a route appear healthy.
