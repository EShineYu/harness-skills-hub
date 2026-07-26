---
name: opa-policy-as-code-review
description: Use when reviewing or repairing Open Policy Agent and Rego policies, authorization decisions, tests, bundles, CI gates, and policy-as-code integrations.
---

# OPA Policy As Code Review

Use this workflow for OPA and Rego policy work:

1. Identify the decision point, input contract, data documents, policy package, bundle source, and enforcement mode.
2. Separate policy logic, Rego syntax, test fixtures, bundle distribution, runtime integration, and audit reporting.
3. Review deny and allow semantics, default rules, undefined values, partial evaluation, and data shape assumptions.
4. Require representative positive, negative, boundary, and missing-field tests before changing enforcement behavior.
5. Check CI gates, admission control, service authorization, Terraform or Kubernetes integrations, and failure modes.
6. Prefer explicit policy exceptions with owner, reason, and expiry over broad bypass rules.
7. Verify with `opa test`, `opa eval`, policy bundle checks, or the integration's dry-run mechanism.

Do not relax authorization or compliance policy just to remove a failing decision without recording accepted risk.
