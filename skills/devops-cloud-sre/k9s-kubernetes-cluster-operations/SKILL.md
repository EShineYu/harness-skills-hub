---
name: k9s-kubernetes-cluster-operations
description: Use when investigating or operating Kubernetes clusters with K9s, including contexts, namespaces, workloads, events, logs, resource usage, and safe diagnostics.
---

# K9s Kubernetes Cluster Operations

Use this workflow for K9s-assisted Kubernetes work:

1. Confirm the kubeconfig context, cluster, namespace, identity, RBAC scope, and production-change policy before inspecting or modifying resources.
2. Correlate workload state with events, logs, readiness, resource requests and limits, service endpoints, and recent deployment changes instead of diagnosing from a single view.
3. Redact secrets, tokens, credentials, personal data, and internal endpoints from copied resource views and logs.
4. Prefer declarative source changes and controlled rollout paths for lasting configuration; treat live edits, deletes, restarts, and exec sessions as scoped operational actions.
5. Verify the affected workload, traffic path, alert state, and rollback condition after an intervention; record the exact context and namespace used.
6. Report observations, impacted resources, actions, evidence, and unverified assumptions.

Never act on the current K9s context by assumption, and never delete or restart production workloads without explicit authorization.
