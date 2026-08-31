---
name: openhands-agent-workflow
description: Use when planning, executing, or reviewing repository-aware coding tasks with OpenHands and its sandboxed agent workflow.
---

# OpenHands Agent Workflow

1. Inspect repository instructions, architecture, tests, and working-tree state before creating a task; state scope, acceptance evidence, and affected paths.
2. Give the agent the smallest useful tool and filesystem permissions; isolate network, credentials, generated files, and production-facing actions behind explicit approval.
3. Break work into bounded exploration, implementation, review, and verification stages, preserving reproducible commands and task context between stages.
4. Require tests or equivalent checks for changed behavior, then inspect the complete diff, logs, and remaining failures before accepting the result.
5. Record assumptions, rollback steps, and unresolved risks; never treat a fluent agent response or a green partial check as proof of correctness.

Do not grant unrestricted repository or production access to a broad natural-language task.
