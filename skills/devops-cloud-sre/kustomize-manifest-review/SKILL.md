---
name: kustomize-manifest-review
description: Use when creating, reviewing, or debugging Kubernetes Kustomize bases and overlays, patches, images, namespaces, labels, or rendered manifests.
---

# Kustomize Manifest Review

Use this workflow for Kustomize changes:

1. Identify the base and overlay graph, target environments, resource ownership, namespaces, images, generators, transformers, and patch types.
2. Render each affected overlay with `kubectl kustomize` or `kustomize build` and inspect the complete output, not only the source YAML.
3. Check patch selectors, name and label changes, generated data, cross-environment drift, security-sensitive fields, and resource requests and limits.
4. Validate rendered objects with the project's Kubernetes schema, policy, and dry-run checks; keep source bases reusable and overlays explicit.
5. Report the exact overlay, rendered behavior, validation command, and any cluster-version or server-side defaulting risk.
