---
name: docker-container-build-review
description: Use when reviewing, debugging, or optimizing Dockerfiles, Compose services, build contexts, image layers, runtime users, health checks, or containerized developer workflows.
---

# Docker Container Build Review

Review container changes from build input to runtime behavior:

1. Identify the Dockerfile, Compose file, build context, target platform, base image, and runtime command.
2. Check dependency caching, copy order, image size, secret handling, and reproducible package installs.
3. Verify runtime user, file permissions, exposed ports, health checks, volumes, and environment contracts.
4. Distinguish local development convenience from production image requirements.
5. Run the smallest build or Compose command that proves the changed path.
6. Report image/runtime behavior, compatibility risk, and exact verification command.

Do not treat a successful image build as proof that the containerized service starts correctly.
