---
name: deno-runtime-tooling
description: Use when creating, reviewing, debugging, or maintaining Deno TypeScript or JavaScript projects, including deno.json, tasks, imports, permissions, tests, formatting, linting, and Node compatibility.
---

# Deno Runtime Tooling

Use this workflow for Deno project changes:

1. Identify the Deno version, project configuration, task entry points, dependency source, deployment target, and any required Node compatibility boundary.
2. Review `deno.json` or `deno.jsonc`, import mappings, compiler options, lockfile expectations, task arguments, and package or workspace configuration before changing commands.
3. Grant the narrowest runtime permissions required by the execution path; keep network, file-system, environment, subprocess, and FFI access explicit.
4. Validate formatting, linting, type checking, and the affected tests through the repository's declared tasks or Deno commands.
5. Report version assumptions, permission changes, cache or lockfile effects, and compatibility paths that were not exercised.

Do not use unrestricted permissions as a default or replace a project's existing task contract without checking its callers.
