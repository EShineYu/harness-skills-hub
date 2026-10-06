---
name: goose-agent-workflow
description: Use when configuring, executing, testing, or reviewing Goose extensible AI-agent workflows for repository work.
---

# Goose Agent Workflow

1. Bound the task, repository paths, model/provider, extensions, and expected acceptance evidence before starting the agent.
2. Grant only the file, shell, network, and extension permissions required; review extension code, commands, environment variables, and data egress.
3. Ask the agent to preserve checkpoints and explain assumptions while it edits, runs tests, or invokes external tools.
4. Verify changed behavior with focused and broader checks, then inspect the full diff, generated files, logs, and secret-handling paths.
5. Keep a reproducible run record with model settings, failures, rollback steps, and any human approvals for externally visible actions.

Do not equate an autonomous Goose run or a clean demo with a reviewed production change.
