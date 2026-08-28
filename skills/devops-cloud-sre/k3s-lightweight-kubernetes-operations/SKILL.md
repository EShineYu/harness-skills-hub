---
name: k3s-lightweight-kubernetes-operations
description: Use when deploying, upgrading, or troubleshooting K3s clusters, agents, networking, storage, ingress, or embedded data stores.
---

# K3s Lightweight Kubernetes Operations

1. Establish the K3s version, server/agent topology, install flags, datastore mode, OS, runtime, and affected workloads before changing a cluster.
2. Trace the failure through node readiness, kubelet/container runtime logs, services, CNI, CoreDNS, storage, ingress, and certificate paths.
3. Check packaged components and disabled addons before installing replacements; keep manifests, Helm values, and node configuration aligned.
4. Plan upgrades and rollback around datastore backups, server ordering, agent compatibility, workload disruption, and post-upgrade health checks.
5. Validate with `kubectl`, K3s logs, rendered manifests, and `k3s check-config` or equivalent host checks; record the exact nodes and commands used.

Do not apply cluster-wide flags, reset datastore state, or replace packaged components without explicit authorization and a recovery path.
