---
name: gradle-build-automation
description: Use when designing, reviewing, debugging, or optimizing Gradle builds, multi-project builds, plugins, dependency resolution, build caching, and CI execution.
---

# Gradle Build Automation

1. Identify the Gradle wrapper version, Java toolchain, project graph, convention plugins, repositories, dependency constraints, and CI entry points before changing the build.
2. Keep settings, version catalogs, plugin management, task inputs/outputs, configuration cache requirements, and publishing metadata explicit and reproducible.
3. Diagnose failures from the smallest relevant task with scans or build reports; distinguish configuration, dependency resolution, compilation, test, packaging, and environment failures.
4. Make caching and parallelism safe by declaring inputs, outputs, isolation, and toolchains; verify clean and incremental builds on a representative matrix.
5. Review dependency upgrades, plugin code, credentials, generated artifacts, and release tasks for compatibility, supply-chain risk, and rollback before enabling them in CI.

Do not rely on an undeclared local JDK, mutate repositories during configuration, commit secrets, or claim a cache improvement without comparable clean and incremental measurements.
