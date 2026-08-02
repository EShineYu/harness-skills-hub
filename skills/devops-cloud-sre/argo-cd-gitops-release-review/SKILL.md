---
name: argo-cd-gitops-release-review
description: Use when reviewing or repairing Argo CD GitOps applications, sync policies, Helm or Kustomize rendering, promotion flows, drift handling, and Kubernetes release safety.
---

# Argo CD GitOps Release Review

Use this workflow for Argo CD and GitOps release work:

1. Identify the application source, destination cluster, namespace ownership, project policy, and promotion path.
2. Review Helm, Kustomize, Jsonnet, or plain manifest rendering before judging live-cluster behavior.
3. Check sync waves, hooks, prune behavior, self-heal, automated sync, diff customizations, and rollback expectations.
4. Verify secrets, RBAC, cluster credentials, namespace boundaries, and allowed repositories before broadening access.
5. Separate desired-state drift, controller lag, unhealthy resources, failed hooks, and invalid manifests.
6. Prefer narrow application or app-of-apps fixes over changing global Argo CD settings.
7. Verify with `argocd app diff`, `argocd app get`, manifest rendering, or the relevant CI release gate.

Do not enable automated sync, pruning, or broad project permissions without making the blast radius explicit.
