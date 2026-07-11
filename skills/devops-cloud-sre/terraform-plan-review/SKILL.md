---
name: terraform-plan-review
description: Use when authoring, reviewing, or debugging Terraform modules, providers, state changes, plans, variables, outputs, workspaces, drift, imports, or infrastructure rollout risk.
---

# Terraform Plan Review

Review Terraform changes from desired infrastructure to state impact:

1. Identify the target workspace, backend, providers, modules, variables, and affected environments.
2. Inspect the plan for create/update/delete/replace actions, dependency edges, computed values, and sensitive outputs.
3. Check provider versions, lifecycle rules, count/for_each keys, imports, moved blocks, remote state, and module boundaries.
4. Look for destructive replacements, address churn, privilege expansion, public exposure, drift masking, and environment cross-talk.
5. Validate with `terraform fmt -check`, `terraform validate`, and a saved `terraform plan` when credentials are available.
6. Report resource-level impact, rollback constraints, and any assumptions that require cloud-side verification.

Do not approve infrastructure changes from HCL readability alone. Tie every recommendation to plan impact.
