---
name: taskfile-build-automation
description: Use when designing, reviewing, or troubleshooting Taskfile workflows for portable builds, dependencies, variables, watch mode, and CI automation.
---

# Taskfile Build Automation

Use this workflow for Taskfile changes:

1. Map task dependencies, variables, platform constraints, sources, generates, shell behavior, included Taskfiles, and CI entry points.
2. Keep tasks deterministic and portable; make environment requirements, quoting, working directories, caching, and failure behavior explicit.
3. Check incremental execution, watch mode, concurrency, status checks, generated artifacts, and cleanup paths for stale or conflicting outputs.
4. Validate dry-run and representative platform commands, including failure and rerun cases; report untested shells, tools, operating systems, or deployment side effects.
