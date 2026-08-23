---
name: mise-development-environment-management
description: Use when configuring, reviewing, or troubleshooting mise tool versions, environment variables, tasks, plugins, activation, or reproducible developer environments.
---

# Mise Development Environment Management

Use this workflow for mise changes:

1. Identify existing version managers, shell activation, repository configuration files, CI images, and the required tools and environment variables.
2. Keep tool versions, plugins, task definitions, and environment values scoped to the repository and compatible with supported developer platforms.
3. Check configuration precedence across global, project, and environment-specific files before changing a version or variable.
4. Treat secrets as externally supplied inputs; do not place credentials in committed mise configuration or task output.
5. Validate installation, activation, task execution, cache behavior, and CI parity with representative commands.
6. Report affected tools, version changes, shell or operating-system assumptions, and rollback steps for failed upgrades.

Do not replace an existing package manager or version manager unless the migration scope, lockfiles, and CI impact are explicit.
