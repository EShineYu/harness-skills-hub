---
name: eslint-code-quality-review
description: Use when configuring, repairing, or reviewing ESLint rules, flat config migration, lint failures, autofix safety, parser/plugin setup, or JavaScript and TypeScript code-quality policy.
---

# ESLint Code Quality Review

Use this workflow for ESLint changes:

1. Identify the ESLint version, config style, parser, plugins, ignore rules, package boundaries, and existing lint command.
2. Separate formatting, correctness, style, security, and framework-specific rules so each rule has a clear reason.
3. Prefer narrow rule changes that match current project conventions and avoid broad disables or noisy churn.
4. Check autofix safety, generated files, monorepo overrides, TypeScript parser project settings, and CI behavior.
5. When migrating to flat config, preserve equivalent file globs, environments, globals, parser options, and plugin rules.
6. Verify with the narrowest lint command first, then run the repository lint target if the rule surface is shared.
7. Report changed rules, expected new findings, intentional suppressions, and residual false-positive risk.

Do not add a rule unless its failure mode is actionable for this project.
