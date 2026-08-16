---
name: semantic-kernel-agent-integration
description: Use when designing, reviewing, debugging, or operating Microsoft Semantic Kernel applications, including kernels, plugins, prompts, agents, tool calls, memory, and model providers.
---

# Semantic Kernel Agent Integration

Use this workflow for Semantic Kernel changes:

1. Identify the Semantic Kernel version, language SDK, kernel lifetime, model provider, prompt source, plugin registration, and request path.
2. Keep plugin function schemas, input validation, authorization, side effects, retries, timeouts, and human-approval points explicit.
3. Separate trusted instructions, user data, retrieved content, tool output, and secrets so untrusted content cannot silently redirect privileged behavior.
4. Make agent state, routing, memory retention, termination conditions, and observability visible for multi-agent or workflow execution.
5. Validate deterministic functions and schemas locally, then run a representative provider-backed path or report the model, cost, and latency behavior not exercised.

Do not grant model-selected tools implicit authority beyond the application's existing authorization boundary.
