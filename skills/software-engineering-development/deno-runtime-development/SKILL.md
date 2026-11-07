---
name: deno-runtime-development
description: Use when building, testing, or reviewing Deno applications, TypeScript modules, permissions, tasks, imports, tooling, and deployable runtime behavior.
---

# Deno Runtime Development

1. Inspect `deno.json`/`deno.jsonc`, import maps, tasks, lockfile policy, target runtime, and required network, environment, file, or subprocess permissions.
2. Prefer web-standard APIs and explicit permissions; keep dependencies pinned through the lockfile and use `deno task` for repeatable workflows.
3. Check formatting, linting, type checking, tests, coverage, and compatibility across local, CI, and deployment targets.
4. Review module boundaries, npm compatibility, edge/runtime constraints, startup behavior, and graceful handling of denied permissions.
5. Verify with the project's Deno commands and a representative run; report untested permissions, network services, or platform-specific behavior.
