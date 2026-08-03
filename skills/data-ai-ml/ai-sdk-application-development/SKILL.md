---
name: ai-sdk-application-development
description: Use when building, reviewing, or debugging TypeScript AI applications with the Vercel AI SDK, including model providers, streaming, tool calls, structured output, agents, UI transport, errors, and usage limits.
---

# AI SDK Application Development

Use this workflow for AI SDK application changes:

1. Identify the AI SDK version, provider adapters, model capabilities, request path, streaming transport, and UI or server boundary.
2. Trace prompts, tools, schemas, retries, cancellation, partial output, error handling, and usage accounting across the request lifecycle.
3. Check validation, authorization around tools, prompt and user-data boundaries, secret handling, timeout behavior, and provider-specific assumptions.
4. Keep model-dependent behavior explicit and preserve the project's existing TypeScript and transport patterns.
5. Verify with deterministic schema/tool tests plus a representative provider or mocked stream; report any live-model, latency, or cost risk not exercised.
