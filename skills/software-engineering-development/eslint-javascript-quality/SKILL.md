---
name: eslint-javascript-quality
description: Use when improving JavaScript or TypeScript quality with ESLint rules, flat config, plugin setup, autofix review, lint failures, CI enforcement, or migration from legacy ESLint configuration.
---

# ESLint JavaScript Quality

Use ESLint to enforce JavaScript and TypeScript quality without hiding behavior changes:

1. Identify the package, runtime, framework, parser, plugins, and existing ESLint config style.
2. Read `eslint.config.*`, `.eslintrc*`, package scripts, TypeScript config, and formatter setup before changing rules.
3. Separate mechanical autofixes from fixes that can alter runtime behavior or public API shape.
4. Check parser options, globals, environments, ignores, overrides, plugin versions, monorepo boundaries, and generated files.
5. Validate with the narrowest lint command first, then the relevant test/build command when fixes touch executable code.
6. Report which rule failures were fixed, which remain intentionally ignored, and which require product or team policy decisions.

Do not run broad autofix and call the result safe without reviewing semantic changes.
