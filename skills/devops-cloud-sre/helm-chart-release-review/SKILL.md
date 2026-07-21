---
name: helm-chart-release-review
description: Use when reviewing Helm charts, values, templates, releases, upgrade safety, Kubernetes manifests, and operational configuration.
---

# Helm Chart Release Review

Use this workflow for Helm chart work:

1. Identify chart versioning, app versioning, values inheritance, target clusters, and release upgrade path.
2. Render templates with representative values before judging Kubernetes output.
3. Check workloads, services, ingress, secrets, RBAC, probes, resources, autoscaling, disruption budgets, and rollback behavior.
4. Review values for safe defaults, clear overrides, backward compatibility, and environment-specific drift.
5. Prefer `helm lint`, template rendering, and a scoped diff or dry-run when the environment permits.
6. Report unverified cluster assumptions and any upgrade or rollback risks.

Do not rely on template syntax alone when rendered manifests or upgrade impact are unknown.
