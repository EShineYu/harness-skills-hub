---
name: firecracker-microvm-operations
description: Use when designing, deploying, upgrading, troubleshooting, or securing Firecracker microVM workloads, snapshots, networking, storage, and host capacity.
---

# Firecracker MicroVM Operations

1. Map host kernel and KVM support, Firecracker version, jailer settings, guest kernel and rootfs provenance, network topology, storage devices, and workload ownership.
2. Validate the VM configuration and API sequence in an isolated host before changing fleet templates, especially machine settings, boot source, drives, network interfaces, and metadata.
3. Treat kernel, rootfs, snapshots, sockets, and jailer paths as versioned supply-chain artifacts with integrity, permissions, and rollback requirements.
4. Plan upgrades around snapshot compatibility, guest-agent behavior, host CPU and memory pressure, network isolation, observability, and an explicit rollback target.
5. Verify boot, workload health, resource limits, logging, metrics, and teardown on representative hosts; report affected templates and immutable artifact versions.

Never expose the Firecracker API socket, relax jailer isolation, or modify a production microVM template without explicit authorization and a tested rollback path.
