---
name: podman-container-operations
description: Use when designing, reviewing, debugging, or operating Podman rootless containers, pods, images, networks, volumes, and systemd services.
---

# Podman Container Operations

1. Define image provenance, rootless or rootful mode, user namespaces, pod topology, networks, volumes, capabilities, and resource limits before changing a workload.
2. Pin trusted image digests, keep registries and credentials scoped, generate minimal secrets, and prefer read-only filesystems and dropped capabilities.
3. Make health checks, restart policy, logging, port exposure, volume ownership, SELinux labels, cgroup limits, and systemd or Quadlet dependencies explicit.
4. Reproduce failures with the same image digest, user namespace, storage driver, network mode, environment, and host kernel; inspect events and generated configuration.
5. Validate with rootless smoke tests, vulnerability scanning, backup/restore of persistent volumes, and a rollback-ready image and unit definition.

Do not run untrusted images as root, publish management sockets or ports without a boundary review, or treat a running container as durable storage.
