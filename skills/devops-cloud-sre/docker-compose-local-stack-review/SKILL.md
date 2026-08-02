---
name: docker-compose-local-stack-review
description: Use when designing, debugging, or hardening Docker Compose local stacks, including service dependencies, health checks, volumes, networking, environment files, build contexts, profiles, and developer startup workflows.
---

# Docker Compose Local Stack Review

Use this workflow for Docker Compose work:

1. Identify Compose file versions, included override files, profiles, env files, service graph, volumes, networks, and developer commands.
2. Separate image build issues, container startup issues, health readiness, networking, persistence, and application configuration.
3. Prefer explicit health checks, stable service names, scoped volumes, and minimal build contexts over sleep loops or host-specific paths.
4. Keep secrets out of committed env files and document required local-only values without inventing credentials.
5. Verify dependency ordering with readiness checks, not just container creation order.
6. Validate with the narrowest Compose command first, then run the intended startup or smoke-test workflow.
7. Report changed ports, volumes, persistence behavior, profiles, and any data reset risk.

Do not replace a deployment platform with Compose; keep the scope to local or lightweight integration environments.
