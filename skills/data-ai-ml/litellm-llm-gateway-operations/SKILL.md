---
name: litellm-llm-gateway-operations
description: Use when designing, configuring, or troubleshooting LiteLLM proxy and SDK integrations for multi-provider routing, budgets, retries, observability, and guardrails.
---

# LiteLLM LLM Gateway Operations

Use this workflow for LiteLLM changes:

1. Map providers, model aliases, authentication, routing rules, fallback and retry policy, spend limits, and request/response transformations.
2. Keep provider-specific capabilities and safety boundaries explicit; protect credentials and user data while preserving streaming, tool-call, and structured-output semantics.
3. Trace callbacks, logs, metrics, tracing, rate limits, caching, and failure classification across proxy, SDK, gateway, and downstream provider layers.
4. Verify with deterministic mocked-provider tests plus a narrow live or staging request when authorized; report cost, latency, quota, and provider-compatibility risks not exercised.
