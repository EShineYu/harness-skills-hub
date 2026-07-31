---
name: pnpm-workspace-maintenance
description: Use when maintaining pnpm projects, workspaces, lockfiles, catalogs, dependency updates, scripts, monorepo package boundaries, or reproducible installs.
---

# pnpm Workspace Maintenance

Keep package management changes reproducible and scoped:

1. Inspect `package.json`, `pnpm-workspace.yaml`, `.npmrc`, lockfile state, workspace packages, and CI install commands.
2. Prefer workspace-aware commands such as `pnpm --filter`, `pnpm -r`, and frozen lockfile checks.
3. Keep dependency changes minimal; separate runtime, dev, peer, and workspace protocol dependencies.
4. Review lockfile diffs for unexpected package graph churn, registry changes, and transitive major upgrades.
5. Use catalogs, overrides, package extensions, or patches only when they solve a concrete dependency policy issue.
6. Validate with install, type/lint/test/build commands that match the affected packages.
7. Record any Node, pnpm, Corepack, or CI version assumptions.

Do not regenerate the whole lockfile as proof of a dependency fix unless the graph change is expected and explained.
