---
name: caddy-web-server-configuration
description: Use when designing, reviewing, debugging, or deploying Caddy web-server configurations, including Caddyfiles, reverse proxies, automatic HTTPS, TLS, routing, headers, logging, certificates, reloads, and container deployments.
---

# Caddy Web Server Configuration

Use this workflow for Caddy changes:

1. Identify the Caddy version, configuration adapter, runtime environment, domain ownership, DNS reachability, upstream service, certificate issuer, ports, and deployment method.
2. Trace route order, matchers, reverse-proxy headers, timeouts, health behavior, redirects, static files, authentication, and error handling before editing the Caddyfile or JSON config.
3. Keep automatic HTTPS assumptions explicit; verify public listener, DNS, firewall, ACME challenge reachability, certificate storage, and renewal ownership.
4. Validate the configuration with Caddy's native adapter or validation command, then use the narrowest authorized reload or staging environment check before production rollout.
5. Report affected hostnames, routes, upstreams, TLS behavior, rollback command, and any traffic, certificate, or observability path not exercised.

Do not change live listeners, certificates, DNS, routes, authentication, or proxy destinations without explicit authorization and a rollback plan.
