---
name: bazel-build-system-workflow
description: Use when designing, debugging, or reviewing Bazel BUILD files, targets, Bzlmod modules, toolchains, dependency graphs, test execution, remote caching, or hermetic builds.
---

# Bazel Build System Workflow

Use this workflow for Bazel changes:

1. Identify the Bazel version, module mode, workspace root, target platform, toolchains, CI entrypoints, and remote cache or execution configuration.
2. Inspect the affected target graph with focused build, test, or query commands before widening work to the repository.
3. Keep BUILD targets explicit about sources, generated outputs, visibility, dependencies, tags, and platform constraints.
4. Prefer declared, reproducible inputs over host tools, undeclared environment variables, mutable downloads, or filesystem assumptions.
5. Review Bzlmod modules, repository rules, lockfiles, extensions, and version constraints as part of the dependency boundary.
6. Treat cache hits and misses as correctness signals: verify action inputs, outputs, environment, and toolchain selection before changing cache policy.
7. Report target scope, affected configurations, command evidence, non-hermetic inputs, and unverified remote-execution assumptions.

Do not solve a target failure by globally cleaning caches or weakening sandboxing without identifying the invalid dependency edge.
