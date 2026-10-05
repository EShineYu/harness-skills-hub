---
name: autogen-multi-agent-orchestration
description: Use when designing, implementing, testing, or reviewing Microsoft AutoGen multi-agent conversations and event-driven runtimes.
---

# AutoGen Multi-Agent Orchestration

Build AutoGen systems around explicit messages, state, and safety boundaries:

1. Choose the appropriate AutoGen API and runtime for the workflow, then define agents, message schemas, topics, termination, and ownership of state.
2. Separate model instructions from application policy, tool implementation, credentials, and durable state; validate all messages crossing agent or service boundaries.
3. Make routing, handoffs, human approval, retries, timeouts, cancellation, and backpressure explicit rather than relying on open-ended conversation.
4. Constrain tools by least privilege and verify authorization, prompt-injection resistance, side-effect idempotency, and secret redaction.
5. Test deterministic message paths with mock models and tools, including malformed messages, duplicate delivery, agent failure, and partial recovery.
6. Instrument traces, token/cost usage, latency, event ordering, and final outcomes; document replay, migration, and shutdown behavior.

Do not treat an agent conversation that reaches a plausible conclusion as proof of correct coordination or safe side effects.
