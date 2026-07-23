---
name: pnpm-workspace-dependency-management
description: Use when configuring, repairing, or reviewing pnpm installs, lockfiles, workspaces, catalogs, overrides, package manager migration, CI caching, or dependency graph behavior in JavaScript and TypeScript repositories.
---

# pnpm Workspace Dependency Management

Use this workflow for pnpm changes:

1. Identify the pnpm version, package manager pin, workspace layout, lockfile state, install command, and CI cache strategy.
2. Inspect `pnpm-workspace.yaml`, package manifests, catalogs, overrides, patched dependencies, and script assumptions before changing dependencies.
3. Separate install determinism, dependency policy, monorepo linking, release scripts, and CI performance concerns.
4. Prefer explicit workspace filters and minimal manifest changes over broad lockfile churn.
5. Check peer dependencies, hoisting settings, node linker behavior, package exports, and cross-package script ordering.
6. Verify with the narrowest `pnpm` command that exercises the changed package, then run the repository install or check target if lockfile behavior changed.
7. Report lockfile impact, dependency graph changes, cache assumptions, and any migration risk.

Do not rewrite dependency policy just to satisfy a single failing install.
