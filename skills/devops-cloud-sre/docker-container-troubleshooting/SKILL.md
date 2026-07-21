---
name: docker-container-troubleshooting
description: Use when debugging Docker image builds, container startup failures, Compose services, networking, volumes, logs, or runtime resource problems.
---

# Docker Container Troubleshooting

Debug Docker problems from the observed failure back to the smallest reproducible container behavior:

1. Identify the failing surface: image build, entrypoint, healthcheck, Compose orchestration, networking, volume mount, permissions, or resource limit.
2. Read the Dockerfile, compose file, env loading path, entrypoint scripts, and relevant logs before proposing changes.
3. Compare expected ports, commands, users, workdirs, mounted paths, and container-to-host or service-to-service network names.
4. Check whether the issue reproduces with a direct `docker build`, `docker run`, or `docker compose` command.
5. Prefer fixes that make the container deterministic: explicit env vars, healthchecks, startup ordering, file ownership, and pinned base image assumptions.
6. Validate with the narrowest relevant Docker command and report any host-specific assumption that remains unverified.

Do not treat a successful image build as proof that the runtime service works.
