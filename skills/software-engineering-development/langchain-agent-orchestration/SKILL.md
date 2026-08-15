---
name: langchain-agent-orchestration
description: Use when designing, reviewing, debugging, or operating LangChain agent orchestration, chains, tools, retrievers, memory, graph/Runnable workflows, tracing, and model call integrations.
---

# LangChain Agent Orchestration

Use this workflow for LangChain work:

1. Identify the LangChain version, model provider integrations, tool/retriever boundaries, memory model, tracing setup, and deployment target before editing orchestration code.
2. Trace a runnable from input through prompt construction, tool selection, retrieval, memory, model calls, parsing, guardrails, and final output.
3. Keep tool schemas, permissions, timeouts, retry policies, token budgets, context injection, and evaluation conditions explicit and reproducible.
4. Review error handling, partial failures, secrets, tracing, rate limits, and provenance for every tool and model call.
5. Validate with focused unit, integration, and end-to-end traces, then report untested provider, tool, or retrieval paths separately.
6. Prefer narrow, composable runnables over monolithic orchestration when the change is difficult to reason about or test.

Do not expose tool credentials, enable arbitrary tool execution, or promote chains without explicit authorization.
