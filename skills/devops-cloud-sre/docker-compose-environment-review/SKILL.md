---
name: docker-compose-environment-review
description: Use when authoring, reviewing, or debugging Docker Compose development or deployment environments, services, networks, volumes, healthchecks, environment variables, profiles, builds, or container startup failures.
---

# Docker Compose Environment Review

Review Compose changes from service intent to runtime behavior:

1. Identify services, images, build contexts, profiles, networks, volumes, ports, dependencies, and target environment.
2. Check environment variable sources, secrets handling, healthchecks, restart policy, resource limits, user permissions, and bind mounts.
3. Look for startup-order hazards, host-port conflicts, persistent volume drift, platform mismatches, and accidental public exposure.
4. Validate with `docker compose config`, focused service startup, logs, and health status when Docker is available.
5. Confirm cleanup and migration expectations for named volumes, local databases, and generated artifacts.
6. Report exact commands run, service-level impact, and any runtime assumptions that require host or cluster verification.

Do not treat YAML parsing as proof that the environment will boot or behave safely.
