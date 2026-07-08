---
name: kubernetes-deployment-review
description: Use when authoring, reviewing, or debugging Kubernetes manifests, Helm charts, Kustomize overlays, workloads, services, ingress, probes, resources, rollout behavior, or cluster deployment changes.
---

# Kubernetes Deployment Review

Review Kubernetes changes from workload intent to runtime behavior:

1. Identify the target namespace, workload kind, rollout path, and traffic entry points.
2. Check selectors, labels, ports, services, ingress, config, secrets, volumes, and service accounts.
3. Verify requests, limits, probes, disruption budgets, autoscaling, and scheduling constraints.
4. Look for rollout hazards: immutable fields, selector drift, missing readiness gates, unsafe image tags, or config changes without restart strategy.
5. Validate with `kubectl diff`, `kubectl apply --dry-run=server`, Helm template/lint, or Kustomize build when available.
6. Report operational risk, required cluster permissions, and the exact verification command used.

Do not treat YAML syntax success as deployment safety. Tie every finding to runtime impact.
