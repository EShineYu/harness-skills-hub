---
name: openai-agents-sdk-development
description: Use when designing, implementing, testing, or reviewing typed multi-agent workflows with the OpenAI Agents SDK for Python.
---

# OpenAI Agents SDK Development

1. Define the agent contract, model/provider boundary, context, tools, handoffs, guardrails, and side effects before writing instructions.
2. Keep tool inputs and outputs typed, validate untrusted content at boundaries, and make retries, timeouts, approvals, and fallbacks explicit.
3. Separate prompts, business logic, provider settings, tracing, and credentials; inject dependencies so deterministic tests do not call live models.
4. Test handoffs, tool authorization, malformed outputs, guardrail trips, provider failures, cancellation, and idempotency with model and tool fakes.
5. Review traces, token/cost limits, privacy, deployment permissions, and compatibility before enabling live traffic.

Do not treat a successful sample trace as evidence that a multi-agent workflow is safe, deterministic, or production-ready.
