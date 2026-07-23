---
name: turborepo-monorepo-build-review
description: Use when configuring, repairing, or reviewing Turborepo task pipelines, caching, package graph behavior, remote cache setup, CI builds, or monorepo performance in JavaScript and TypeScript repositories.
---

# Turborepo Monorepo Build Review

Use this workflow for Turborepo work:

1. Identify the Turborepo version, package manager, workspace graph, `turbo.json`, CI command, and cache mode.
2. Map each task's inputs, outputs, dependencies, environment variables, persistent services, and pass-through arguments.
3. Separate correctness dependencies from performance tuning so cache changes do not hide missing build edges.
4. Prefer explicit task outputs and env declarations over broad invalidation or unbounded cache misses.
5. Check package filters, affected builds, remote cache credentials, generated artifacts, and framework-specific build directories.
6. Verify with a narrow filtered task first, then run the relevant repository build or CI command when pipeline behavior changed.
7. Report cache hit expectations, invalidation sources, graph changes, and any CI-only assumptions.

Do not optimize cache behavior before confirming the task graph is correct.
