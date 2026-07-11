---
name: eslint-javascript-quality
description: Use when configuring, reviewing, or repairing ESLint rules, flat config migrations, JavaScript/TypeScript lint failures, formatter boundaries, or CI quality gates.
---

# ESLint JavaScript Quality

Keep linting changes narrow and behavior-aware:

1. Identify the active ESLint version, config format, parser, plugins, ignores, and package-manager workspace boundary.
2. Reproduce the exact lint failure before changing rules or source code.
3. Prefer fixing real code issues over suppressing rules; document intentional exceptions.
4. Keep formatter ownership clear between ESLint, Prettier, Biome, or framework tooling.
5. Verify with the project lint command and any affected typecheck or test command.
6. Report changed rules, changed code behavior, and remaining warnings separately.

Do not silence a rule globally just to make one file pass.
