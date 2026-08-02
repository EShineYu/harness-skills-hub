---
name: pulumi-infrastructure-review
description: Use when reviewing Pulumi infrastructure programs, previews, stacks, providers, secrets, components, or cloud resource lifecycle changes.
---

# Pulumi Infrastructure Review

Use this workflow for Pulumi changes:

1. Identify the language runtime, Pulumi version, stack, providers, config, secrets provider, state backend, and deployment target.
2. Read component boundaries, resource names, aliases, imports, transformations, outputs, and cross-stack references before judging the preview.
3. Inspect previews for destructive replacement, public exposure, broad IAM, missing encryption, secret leakage, and dependency-order surprises.
4. Keep cloud intent explicit in code and avoid hiding infrastructure changes behind opaque helper abstractions.
5. Verify with `pulumi preview` or the project equivalent when credentials permit; separate preview evidence from static review.
6. Report stack-specific assumptions, state migration risk, rollback options, and unverified provider behavior.

Do not approve a Pulumi update based only on type-checking when preview impact is unknown.
