---
name: github-ci-repair
description: Use when a GitHub pull request, branch, or workflow has failing CI and the agent needs to inspect logs, identify root cause, fix, and verify the workflow.
---

# GitHub CI Repair

When CI fails:

1. Identify the exact failing workflow, job, step, and log excerpt.
2. Check whether the failure is deterministic, flaky, environmental, or caused by recent code.
3. Reproduce locally when possible with the closest equivalent command.
4. Fix the smallest responsible source, test, dependency, or workflow configuration.
5. Rerun the focused local command, then rerun or request rerun of the CI job.
6. Report the workflow name, failing step, root cause, change, and verification status.

Do not guess from job names alone. Prefer GitHub CLI or workflow logs over summaries.
