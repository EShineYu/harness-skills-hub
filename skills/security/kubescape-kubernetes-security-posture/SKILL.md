---
name: kubescape-kubernetes-security-posture
description: Use when assessing Kubernetes manifests, clusters, or CI artifacts for security posture and misconfiguration risks with Kubescape.
---

# Kubescape Kubernetes Security Posture

1. Set the scan scope and target context explicitly; prefer manifests, Helm output, or a non-production cluster before querying production.
2. Map findings to concrete workload ownership, threat impact, and applicable framework or policy rather than chasing a raw score.
3. Prioritize exposed credentials, excessive RBAC, privileged workloads, unsafe network paths, vulnerable images, and missing workload hardening.
4. Fix the source manifest or policy, document justified exceptions with expiry, and rescan the same scope to prove remediation.
5. Keep kubeconfigs, scan reports, image metadata, and cluster identifiers out of untrusted logs and tickets.

Do not bulk-apply remediations or weaken admission controls only to improve a compliance score.
