---
name: dagger-ci-automation
description: Use when designing, debugging, or reviewing Dagger pipelines that build, test, package, or deploy code locally or in CI.
---

# Dagger CI Automation

1. Map the Dagger module, function inputs, container boundaries, mounts, secrets, services, caches, and CI entrypoint before editing a pipeline.
2. Keep steps deterministic and portable; pin images and tools, declare working directories, and avoid host-specific state leaking into containers.
3. Review cache keys, parallelism, retries, logs, artifact hand-off, and cleanup so failures are diagnosable and reruns are safe.
4. Treat secrets as ephemeral inputs; verify they are not copied into layers, logs, artifacts, or cache contents.
5. Validate with the repository's `dagger call` or wrapper command locally, then exercise the same function and environment contract in CI.

Do not treat a locally green pipeline as proof that remote runners, credentials, or deployment side effects are correct.
