---
name: dify-agentic-workflow-development
description: Use when designing, implementing, or evaluating Dify applications, agent workflows, RAG pipelines, and model/tool integrations.
---

# Dify Agentic Workflow Development

1. Define the application contract, user inputs, output schema, latency budget, data ownership, and failure behavior before selecting Dify nodes or providers.
2. Compose explicit workflow steps for retrieval, tool calls, model generation, routing, and human review; document state and handoffs between nodes.
3. Keep provider keys, secrets, prompts with sensitive context, and tenant data in managed configuration; enforce retrieval permissions before content enters a prompt.
4. Evaluate representative inputs for groundedness, safety, cost, latency, and tool failure paths; version prompts, datasets, and workflow exports together.
5. Observe traces and token usage with redaction, test provider fallbacks and rate limits, and document deployment, rollback, and data-retention boundaries.

Do not equate a successful demo response with a production-ready Dify workflow.
