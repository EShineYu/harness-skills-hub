---
name: langgraph-agent-workflow-review
description: Use when building or reviewing LangGraph agent graphs, state schemas, nodes, edges, checkpoints, tool calls, memory, retries, human-in-the-loop flows, or evaluations.
---

# LangGraph Agent Workflow Review

Treat agent graphs as stateful distributed workflows:

1. Identify the graph objective, state schema, nodes, edges, entry points, termination conditions, and persistence requirements.
2. Make state transitions explicit and deterministic where possible; isolate LLM calls from routing, validation, and side effects.
3. Review tool calling, retries, idempotency, checkpointing, resumability, human review gates, and failure recovery.
4. Check memory boundaries so private context, long-term state, and per-run state do not bleed together.
5. Add focused evaluations for routing, tool selection, refusal/error paths, and expected final state.
6. Instrument graph runs with trace IDs, node timings, token/cost accounting, and structured error reporting.
7. Verify behavior with representative fixtures before relying on live model performance.

Do not hide critical workflow decisions inside a prompt when they can be represented in graph state or code.
