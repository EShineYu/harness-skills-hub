---
name: kind-kubernetes-cluster-testing
description: Use when creating, configuring, testing, or troubleshooting local Kubernetes clusters with kind for development, integration tests, and CI.
---

# kind Kubernetes Cluster Testing

1. Pin the Kubernetes and kind versions, container runtime, node images, networking assumptions, and test purpose before creating a cluster.
2. Keep cluster configuration declarative: define control-plane and worker nodes, mounts, extra ports, registries, feature gates, and labels in versioned config.
3. Load or build images deliberately, avoid accidental registry pulls, and verify image tags, readiness, namespaces, and resource limits before tests run.
4. Exercise the same install, upgrade, networking, storage, and cleanup paths used by CI; collect cluster events, pod logs, and manifests on failure.
5. Isolate parallel clusters, use deterministic names, and delete only the intended test resources after preserving artifacts needed for diagnosis.

Do not point destructive tests at a shared cluster, rely on host-specific defaults, or call a test green when the cluster bootstrap was incomplete.
