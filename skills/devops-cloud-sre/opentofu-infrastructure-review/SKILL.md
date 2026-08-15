---
name: opentofu-infrastructure-review
description: Use when reviewing OpenTofu modules, plans, providers, state changes, and infrastructure pull requests for safety, drift, and operational risk in OpenTofu-managed IaC.
---

# OpenTofu Infrastructure Review

Use this workflow for OpenTofu changes:

1. Identify the OpenTofu version, module boundaries, provider versions, backends, variables, outputs, and planned environments before judging the diff.
2. Prefer `tofu fmt`, `tofu validate`, and a scoped `tofu plan` when the environment permits.
3. Inspect resources for destructive replacement, broad permissions, public exposure, missing encryption, unsafe defaults, and lifecycle drift.
4. Check module interfaces for backward compatibility and clear variable validation, including OpenTofu-specific state and registry behavior.
5. Separate plan evidence from code inspection and call out anything not validated against a real plan.
6. Recommend the smallest change that reduces blast radius while preserving the intended infrastructure change.

Do not approve infrastructure changes based only on syntax if plan impact is unknown.
