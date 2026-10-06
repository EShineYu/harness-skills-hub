---
name: langflow-agent-workflow-development
description: Use when designing, testing, reviewing, or deploying Langflow visual AI agents and workflows.
---

# Langflow Agent Workflow Development

1. Define the user journey, model/provider boundary, data sources, tools, memory, and safety constraints before assembling a flow.
2. Keep component inputs and outputs explicit; validate untrusted content at boundaries and isolate secrets, credentials, and external side effects.
3. Inspect the complete graph, dependencies, prompt templates, retrieval settings, and failure paths rather than trusting a visually connected flow.
4. Test representative, malformed, timeout, provider-error, and authorization cases; pin exports and record the model and component versions used.
5. Review observability, cost, latency, deployment permissions, and rollback evidence before promoting a flow.

Do not treat a successful playground response as proof that a Langflow workflow is reliable or safe to deploy.
