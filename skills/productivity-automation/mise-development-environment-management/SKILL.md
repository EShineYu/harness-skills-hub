---
name: mise-development-environment-management
description: Use when standardizing project tool versions, environment activation, and repeatable developer tasks with mise.
---

# Mise Development Environment Management

1. Inspect existing version-manager, task-runner, CI, and lockfile conventions before introducing or changing mise configuration.
2. Declare project-scoped tool versions and tasks in reviewed configuration; pin versions when reproducibility matters and explain intentional floating versions.
3. Keep tasks small, deterministic, and composable, with explicit inputs, outputs, working directories, and non-zero failure behavior.
4. Use approved secret and environment-loading mechanisms; never commit credentials or silently trust unreviewed configuration.
5. Verify activation and the affected tasks in a clean shell or disposable environment, then document migration or rollback steps.

Do not replace an existing toolchain manager wholesale without a compatibility and CI migration plan.
