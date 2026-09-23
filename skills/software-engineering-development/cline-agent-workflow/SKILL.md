---
name: cline-agent-workflow
description: Use when configuring, reviewing, or operating the open-source Cline coding agent across IDE, terminal, desktop, headless, MCP, model, and project-rule workflows.
---

# Cline Agent Workflow

1. Define the task boundary, repository instructions, approval points, tools, model, and sensitive paths before starting an agent session.
2. Keep project rules, reusable workflows, MCP servers, and environment variables explicit and versioned; grant the smallest useful filesystem and command permissions.
3. Ask the agent to inspect current code and tests before edits, state assumptions, and make small reversible changes with focused verification.
4. For CLI or CI runs, pin versions and prompts, capture logs and exit codes, and make retries idempotent; review generated patches as ordinary code.
5. Remove secrets from prompts and logs, validate tool outputs, and stop when the task exceeds the approved scope or requires an unreviewed destructive action.

Do not treat an agent plan as approval, allow unrestricted shell access by default, or merge generated changes without diff and test review.
