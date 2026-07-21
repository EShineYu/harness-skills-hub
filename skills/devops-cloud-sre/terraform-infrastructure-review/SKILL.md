---
name: terraform-infrastructure-review
description: Use when reviewing Terraform modules, plans, providers, state changes, or infrastructure pull requests for safety, drift, and operational risk.
---

# Terraform Infrastructure Review

Follow this workflow for Terraform changes:

1. Read the module boundaries, provider versions, backends, variables, and outputs before judging the diff.
2. Prefer `terraform fmt`, `terraform validate`, and a scoped `terraform plan` when the environment permits.
3. Inspect resources for destructive replacement, broad IAM permissions, public exposure, missing encryption, unsafe defaults, and lifecycle drift.
4. Check module interfaces for backward compatibility and clear variable validation.
5. Separate plan evidence from code inspection and call out anything not validated against a real plan.
6. Recommend the smallest change that reduces blast radius while preserving the intended infrastructure change.

Do not approve infrastructure changes based only on syntax if plan impact is unknown.
