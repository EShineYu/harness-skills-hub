---
name: pre-commit-hook-maintenance
description: Use when adding, reviewing, debugging, or updating pre-commit hooks and repository checks across multiple languages, local workflows, and CI.
---

# Pre-commit Hook Maintenance

Use this workflow for pre-commit changes:

1. Identify the repository languages, existing `.pre-commit-config.yaml`, hook stages, pinned revisions, CI entry points, and expected developer workflow.
2. Check hook IDs, file types, exclusions, arguments, environments, ordering, and whether each hook is deterministic and scoped to the changed files.
3. Validate configuration and run the affected hooks against representative files before running the full suite.
4. Keep revisions explicit, avoid duplicate checks, and document intentional skips or slow hooks; update revisions only when requested or justified by a failing compatibility check.
5. Verify the same path used by local development and CI, then report the hook command, changed files, and any environment-dependent behavior.
