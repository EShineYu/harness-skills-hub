---
name: qwen-code-agent-workflow
description: Use when configuring, operating, or reviewing Qwen Code as a terminal coding agent, including repository context, approvals, MCP tools, authentication, and scripted runs.
---

# Qwen Code Agent Workflow

1. Record the repository scope, Qwen Code version, model/auth path, tool permissions, approval mode, and whether the run is interactive or CI-driven.
2. Read local agent instructions before granting write access; keep prompts, repository rules, and MCP configuration scoped to the task and free of secrets.
3. Prefer a small representative task first, inspect proposed edits and commands, and require explicit review before destructive, networked, or production-facing actions.
4. For automation, define inputs, output format, timeouts, retries, checkpoints, exit handling, and retained evidence; redact credentials and user data from logs.
5. Report the exact context files, tools, model/auth path, changed files, verification evidence, and unverified external dependencies.

Do not treat an agent response as approval for destructive actions or store API keys, tokens, or private prompts in repository context files.
