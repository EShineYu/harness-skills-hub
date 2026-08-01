---
name: vite-frontend-build-review
description: Use when configuring, debugging, or reviewing Vite frontend builds, dev server behavior, plugins, dependency optimization, SSR, or library mode.
---

# Vite Frontend Build Review

Use this workflow for Vite projects:

1. Identify the Vite version, framework plugin, package manager, entrypoints, build target, SSR mode, and deployment environment.
2. Keep dev server behavior, production build output, preview behavior, and test setup separate; do not assume one proves the others.
3. Review plugins, aliases, environment variables, asset handling, dependency optimization, CSS processing, and chunk output together.
4. Preserve existing framework conventions and avoid broad config rewrites when a scoped plugin or option fixes the problem.
5. Verify with the repository's lint/typecheck plus `vite build` or the package script that wraps it; use `vite preview` or a browser pass for route/runtime issues.
6. Report any unverified browser target, SSR adapter, CDN path, or environment variable assumption.

Do not introduce a second bundler or package manager unless the task is an explicit migration.
