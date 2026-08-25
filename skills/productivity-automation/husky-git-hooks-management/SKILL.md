---
name: husky-git-hooks-management
description: Use when configuring, reviewing, or repairing Husky Git hooks, prepare scripts, hook commands, local quality gates, and their CI relationship.
---

# Husky Git Hooks Management

Use this workflow for Husky hook work:

1. Identify the package manager, package scripts, Husky version, hook directory, affected repositories, and the quality gate that each hook enforces.
2. Keep hooks fast, deterministic, and scoped to changed files when practical. Put broad, slow, or network-dependent checks in CI instead.
3. Ensure the installation path works for fresh clones and CI without relying on a developer's global state or a specific shell profile.
4. Preserve arguments and exit codes so a failed check blocks the intended Git action with an actionable message.
5. Avoid printing secrets or reading sensitive environment values in hooks. Document an explicit, exceptional bypass process rather than silently bypassing failures.
6. Test fresh installation and the relevant Git action, then verify that CI retains the authoritative checks.

Do not add surprise mutating hooks or make local hooks the sole enforcement point for critical controls.
