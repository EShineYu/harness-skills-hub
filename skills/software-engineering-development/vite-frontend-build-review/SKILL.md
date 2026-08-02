---
name: vite-frontend-build-review
description: Use when configuring, migrating, or debugging Vite projects, including dev server behavior, production builds, plugin order, dependency pre-bundling, environment variables, library mode, or framework integrations.
---

# Vite Frontend Build Review

Use this workflow for Vite work:

1. Identify the Vite version, framework plugin, package manager, entry points, config files, env files, and build commands.
2. Separate dev-server behavior, dependency optimization, production bundling, SSR, preview, and test tooling before changing config.
3. Inspect plugin order, aliases, asset handling, CSS pipeline, dynamic imports, and server proxy rules for the reported symptom.
4. Keep environment variables explicit and verify only intended `VITE_` variables reach client code.
5. Prefer narrow config changes over replacing the build stack or adding broad compatibility plugins.
6. Validate with the smallest relevant command first, then run the project build or affected framework check.
7. Report bundle, runtime, env, and plugin behavior changes, including any remaining framework-specific caveats.

Do not migrate a project to Vite unless the repository already has that goal.
