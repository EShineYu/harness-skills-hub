---
name: nx-monorepo-task-graph
description: Use when reviewing, debugging, or optimizing Nx monorepo projects, affected commands, project graphs, generators, executors, or cache behavior.
---

# Nx Monorepo Task Graph

Use this workflow for Nx workspaces:

1. Identify the Nx version, package manager, workspace layout, project configuration, inferred tasks, and CI command entrypoints.
2. Inspect affected projects and task dependencies before widening commands to the whole monorepo.
3. Keep project graph boundaries explicit: source roots, tags, dependency constraints, buildable libraries, and generated files.
4. Treat cache behavior as part of correctness. Check inputs, outputs, environment variables, and remote cache assumptions before changing task configuration.
5. Prefer existing generators and executors over hand-written config when the repository already uses them.
6. Verify with the narrowest meaningful command, such as `nx affected -t test,build`, `nx run <project>:<target>`, or the CI wrapper used by the repo.

Report any base branch, remote cache, or affected-file assumption that was not verified locally.
