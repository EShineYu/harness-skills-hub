---
name: crossplane-cloud-control-plane
description: Use when designing, reviewing, or troubleshooting Crossplane providers, compositions, claims, managed resources, or platform APIs.
---

# Crossplane Cloud Control Plane

1. Map the platform API from claim or composite resource through XRD, composition, functions, provider configuration, and managed resources.
2. Inspect schemas, revisions, selectors, references, conditions, events, credentials, and namespace or cluster scope before changing reconciliation logic.
3. Make provisioning, update, deletion, import, and `managementPolicies` behavior explicit; protect production resources from accidental orphan or destroy actions.
4. Render and validate composed resources with representative inputs, then inspect controller logs and status transitions for dependency or permission failures.
5. Verify provider versions, RBAC, secret stores, drift handling, and rollout or rollback sequencing in the target cluster.

Do not broaden provider credentials or enable destructive deletion policies merely to make a composite resource become Ready.
