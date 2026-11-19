---
name: oxlint-javascript-linting
description: Configure, migrate, or diagnose Oxlint lint rules and CI checks in JavaScript and TypeScript projects.
---

# Oxlint JavaScript Linting

1. Inspect the lockfile, installed Oxlint version, workspace roots, existing ESLint configuration and CI invocation. Use documentation matching that version before choosing flags or configuration fields.
2. Run the existing lint command and a read-only Oxlint check on the same source scope. Compare rule coverage, plugins, severities, ignored paths and exit behavior; speed alone does not establish equivalent enforcement.
3. Configure only supported rules and plugins. Retain ESLint checks without an Oxlint equivalent, and avoid removing an ESLint configuration merely because Oxlint reports no errors. Distinguish linting from formatting and TypeScript compilation.
4. Start without automatic fixes. If fixes are requested, restrict them to the agreed paths, inspect the full diff and validate behavior affected by each changed expression. Review unsafe fixes separately before applying them.
5. Reuse the repository's pinned package-manager command in local development and CI. Check one known violation, one clean file, ignored/generated files and the command exit status before replacing a gate.

Report uncovered rules, version-dependent features and runtime checks that remain necessary. Do not claim a clean lint run proves type safety or behavioral correctness.
