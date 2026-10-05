---
name: crewai-multi-agent-workflow-development
description: Use when designing, implementing, testing, or reviewing CrewAI role-based agents, crews, and flows.
---

# CrewAI Multi-Agent Workflow Development

Design CrewAI workflows as explicit, testable systems:

1. Start with the business outcome and decide whether one agent, a crew, or a flow is justified; avoid adding agents where a deterministic function is enough.
2. Define each role, task contract, expected output, dependencies, process, delegation policy, and termination condition before writing prompts.
3. Keep tools narrow and typed, validate untrusted inputs and tool results, and isolate credentials, side effects, and approval boundaries.
4. Make memory, knowledge sources, retries, timeouts, model selection, rate limits, and human handoffs observable and configurable.
5. Test task routing, delegation, malformed outputs, tool failures, retries, idempotency, and unsafe requests with mocked models and tools.
6. Record provenance, cost, latency, and final artifacts; document how to resume, replay, or safely stop a long-running crew or flow.

Do not equate a fluent multi-agent transcript with correctness, authorization, reliability, or production readiness.
