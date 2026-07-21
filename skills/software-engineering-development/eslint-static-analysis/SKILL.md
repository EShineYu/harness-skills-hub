---
name: eslint-static-analysis
description: Use when configuring, reviewing, or fixing JavaScript and TypeScript ESLint rules, flat config, plugin setup, lint failures, autofix safety, or CI lint enforcement.
---

# ESLint Static Analysis

Use ESLint as a behavior-aware quality gate:

1. Identify the target package, language mode, runtime, parser, plugins, and existing config format.
2. Read `eslint.config.*`, legacy `.eslintrc*`, package scripts, TypeScript config, and CI lint commands before changing rules.
3. Separate safe formatting/autofix cleanup from semantic fixes that can alter runtime behavior.
4. Check parser options, globals, environments, overrides, ignores, monorepo boundaries, and generated files.
5. Validate with the narrowest lint command first, then the relevant package or CI command.
6. Report which warnings were fixed, which were intentionally ignored, and what test coverage is still needed.

Do not run broad autofix and call it safe without reviewing behavior-sensitive changes.
