---
name: github-cli-workflow
description: Use when reviewing, automating, or troubleshooting GitHub work with the GitHub CLI, including authentication, repository context, issues, pull requests, Actions runs, releases, API queries, and scripts.
---

# GitHub CLI Workflow

Use this workflow for GitHub CLI changes:

1. Confirm the active host, authenticated account, repository, organization, permissions, and intended target before running mutating commands.
2. Inspect repository state and existing issue, pull request, workflow, release, or API data before creating, editing, merging, rerunning, or deleting anything.
3. Prefer explicit `--repo`, branch, label, and input flags in scripts so automation does not act on an inferred repository or user context.
4. Keep tokens out of shell history, logs, committed files, and command output; use the narrowest scopes and avoid printing secret-bearing API responses.
5. Validate the narrowest read-only query or dry-run equivalent first, then report the command, target, resulting URL or identifier, and any action not verified.

Do not merge pull requests, change repository settings, rerun workflows, publish releases, or modify GitHub resources without explicit authorization.
