---
name: dagger-ci-pipeline-development
description: Use when building or reviewing Dagger CI pipelines that compose containerized build, test, scan, and release steps.
---

# Dagger CI Pipeline Development

1. Model the pipeline as explicit, composable stages with pinned inputs, well-defined outputs, and minimal permissions per stage.
2. Use cache volumes intentionally and invalidate them when dependency or toolchain inputs change; never use cache state as correctness evidence.
3. Pass credentials only through supported secret mechanisms and avoid printing secrets, tokens, or signed URLs in logs and artifacts.
4. Separate build, test, scan, and publish gates; make publication conditional on verified immutable artifacts and explicit release approval.
5. Exercise the affected module locally or in a disposable CI context, then inspect logs, exit codes, and produced artifacts.

Do not let a convenience pipeline acquire production deployment or registry-publish privileges by default.
