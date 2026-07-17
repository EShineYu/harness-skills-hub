---
name: dockerfile-container-hardening
description: Use when reviewing Dockerfiles, container images, build stages, base images, package installation, runtime users, secrets, or supply-chain hardening with Hadolint-style checks.
---

# Dockerfile Container Hardening

Use this workflow for Dockerfile and image review:

1. Identify the runtime, build stages, base image, package manager, exposed ports, entrypoint, and deployment target.
2. Check base image pinning, package cache cleanup, reproducible installs, multi-stage boundaries, and layer ordering.
3. Look for secrets in build args, copied files, package registries, logs, and image layers.
4. Verify least-privilege runtime users, file ownership, writable paths, health checks, and unnecessary capabilities.
5. Run existing container linting, Hadolint, image scanning, or build commands when available.
6. Report concrete risks, affected layers, fix commands, and any tradeoffs around image size or reproducibility.

Do not claim an image is hardened from lint success alone. Tie findings to runtime or supply-chain impact.
