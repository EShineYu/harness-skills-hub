---
name: github-actions-workflow-authoring
description: Use when creating or reviewing GitHub Actions workflows, reusable workflows, matrices, permissions, caching, artifacts, environments, or CI/CD release gates.
---

# GitHub Actions Workflow Authoring

1. Identify triggers, required checks, deployment environments, secrets, permissions, and the supported runner/OS matrix.
2. Prefer least-privilege `GITHUB_TOKEN` permissions, pinned third-party actions, explicit tool versions, and deterministic dependency caching.
3. Design job dependencies, concurrency cancellation, matrix coverage, artifact retention, and failure/rollback behavior before editing YAML.
4. Reuse local or organization workflows where appropriate; keep build, test, security, and release gates observable and independently rerunnable.
5. Validate YAML and expressions, then run the repository's lint/test or an equivalent dry run; report any platform-specific or secret-dependent paths not exercised.
