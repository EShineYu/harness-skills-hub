---
name: github-actions-workflow-review
description: Use when reviewing or debugging GitHub Actions workflows, including events, permissions, secrets, matrices, caching, artifacts, and local reproduction with act.
---

# GitHub Actions Workflow Review

Use this workflow for GitHub Actions changes:

1. Trace the triggering event, job dependencies, conditions, inputs, matrix expansion, runner images, environments, and outputs.
2. Review least-privilege permissions, secret and token flow, untrusted pull-request inputs, action pinning, and shell injection boundaries.
3. Check caching keys, artifact retention, concurrency, retries, timeout limits, service containers, and reproducibility across runners.
4. Reproduce supported workflow paths locally with `act` where practical, but distinguish local emulation from GitHub-hosted runner behavior.
5. Validate the changed workflow with focused runs or static inspection and report any cloud-only, secret-dependent, or permission-dependent risk.
