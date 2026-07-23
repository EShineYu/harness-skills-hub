---
name: biome-web-toolchain-review
description: Use when configuring, migrating, or reviewing Biome formatting, linting, import organization, editor integration, CI checks, or replacement of ESLint and Prettier in JavaScript and TypeScript projects.
---

# Biome Web Toolchain Review

Use this workflow for Biome work:

1. Identify the Biome version, config file, enabled formatter/linter/organize-imports settings, package boundaries, and existing lint or format commands.
2. Compare current behavior with any ESLint, Prettier, Rome, or custom scripts being replaced so rule coverage and ignores remain intentional.
3. Keep formatter, lint correctness, style policy, generated files, and CI enforcement separate in the review.
4. Prefer narrow config changes and per-glob overrides over broad disables or repository-wide churn.
5. Verify editor integration, monorepo package discovery, ignored paths, staged-file tooling, and CI command behavior.
6. Run the narrowest Biome check first, then the repository quality command if Biome affects shared workflows.
7. Report changed rules, expected findings, autofix safety, and any remaining ESLint or Prettier gap.

Do not migrate an entire toolchain unless the project already intends to consolidate on Biome.
