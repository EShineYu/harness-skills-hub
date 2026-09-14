---
name: gemini-cli-agent-workflow
description: Use when configuring, reviewing, automating, or troubleshooting Gemini CLI sessions, GEMINI.md context, MCP integrations, authentication, checkpoints, and non-interactive execution.
---

# Gemini CLI Agent Workflow

Use this workflow for Gemini CLI work:

1. Identify the installed release channel, authentication mode, model and quota constraints, repository scope, tool permissions, and whether the task is interactive, scripted, or CI-driven.
2. Keep `GEMINI.md` instructions specific to the repository and review their hierarchy with existing project rules; record assumptions instead of burying imperative behavior in context files.
3. Add MCP servers only with a clear capability and trust boundary; minimize credentials, filesystem scope, network access, and tool permissions, then verify exposed resources and actions.
4. For automation, make inputs, output format, exit handling, timeouts, checkpoints, retries, and human-review gates explicit; preserve logs needed to diagnose a failed run without recording secrets.
5. Validate the smallest representative session first, inspect every proposed file or command effect, and report the model, auth path, context files, tools, approval mode, and unverified external dependencies.

Do not place API keys, tokens, private prompts, or production data in `GEMINI.md`, command history, or captured output, and do not treat an agent response as approval for destructive actions.
