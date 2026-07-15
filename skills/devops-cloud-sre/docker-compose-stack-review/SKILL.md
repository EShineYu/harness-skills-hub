---
name: docker-compose-stack-review
description: Use when authoring, reviewing, or debugging Docker Compose services, local development stacks, volumes, networks, healthchecks, environment variables, images, or container startup behavior.
---

# Docker Compose Stack Review

Review Compose stacks from developer intent to running containers:

1. Identify the target profile, services, images, build contexts, networks, volumes, ports, and dependencies.
2. Check environment variables, secrets, healthchecks, restart policies, resource limits, user permissions, and bind mounts.
3. Look for startup ordering assumptions, missing readiness checks, host-port conflicts, mutable tags, data-loss risks, and platform mismatch.
4. Validate config with `docker compose config`, then start only the necessary services when possible.
5. Inspect logs, health status, exposed ports, and persistent volume effects for the changed services.
6. Report exact commands used, remaining host assumptions, and cleanup steps if local state was created.

Do not assume `depends_on` proves readiness. Verify the service behavior that callers actually need.
