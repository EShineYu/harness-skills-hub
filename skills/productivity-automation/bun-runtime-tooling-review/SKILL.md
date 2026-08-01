---
name: bun-runtime-tooling-review
description: Use when configuring, debugging, or reviewing Bun runtime, package management, scripts, tests, bundling, or Node compatibility behavior.
---

# Bun Runtime Tooling Review

Use this workflow for projects that use Bun:

1. Identify the Bun version, lockfile, package manager boundary, runtime entrypoints, test commands, bundling mode, and Node compatibility needs.
2. Keep Bun-specific APIs, Node-compatible code paths, package scripts, and deployment runtime expectations distinct.
3. Review `bun.lock`, dependency installation, workspaces, script execution, test setup, transpilation, environment variables, and native module assumptions together.
4. Do not mix npm, pnpm, or Yarn lockfiles into a Bun-managed project unless the repository already has a documented hybrid workflow.
5. Verify with the project's Bun commands, such as `bun install --frozen-lockfile`, `bun test`, `bun run <script>`, or the CI wrapper.
6. Report any unverified platform, Node API compatibility, package registry, or deployment runtime assumption.

Do not rewrite stable Node tooling to Bun unless the migration is explicitly requested.
