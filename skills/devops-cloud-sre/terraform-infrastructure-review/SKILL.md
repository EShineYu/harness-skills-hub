---
name: terraform-infrastructure-review
description: Use when authoring, reviewing, debugging, or planning Terraform modules, providers, state changes, plans, variables, outputs, IAM, networking, drift, imports, or infrastructure rollout safety.
---

# Terraform Infrastructure Review

Review infrastructure changes from intent to state impact:

1. Identify the workspace, backend, providers, modules, target resources, and ownership boundary.
2. Inspect variables, locals, outputs, provider versions, lifecycle rules, dependencies, and naming conventions.
3. Compare the plan against intended creates, updates, destroys, replacements, and sensitive values.
4. Check state migration, imports, drift, IAM blast radius, network exposure, and secret handling.
5. Validate with `terraform fmt`, `terraform validate`, `terraform plan`, or policy checks when available.
6. Report destructive changes, rollout order, rollback limits, and the exact command evidence.

Do not approve Terraform based on syntax alone. The plan is the behavioral contract.
