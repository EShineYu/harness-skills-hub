---
name: prettier-code-formatting
description: Use when configuring, applying, or reviewing Prettier formatting across JavaScript, TypeScript, JSON, CSS, Markdown, or supported project files.
---

# Prettier Code Formatting

1. Identify the Prettier version, configuration files, plugins, ignore rules, package manager, and files in scope before formatting.
2. Separate formatting-only changes from semantic edits; preserve generated files, vendored code, and intentional exceptions through explicit ignores.
3. Resolve conflicts with ESLint, editor settings, import sorters, and CI by choosing one authoritative formatter path and documenting overrides.
4. Prefer repository-local commands and pinned versions; inspect the diff for accidental line-ending, quote, prose, or generated-file churn.
5. Verify with `prettier --check` (or the project wrapper), then run the narrowest relevant lint, typecheck, and tests.

Do not use a broad formatter run to hide unrelated code changes or silently rewrite files outside the requested scope.
