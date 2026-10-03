---
name: pydantic-ai-agent-development
description: Use when designing, implementing, testing, or reviewing typed Python agents and model integrations with Pydantic AI.
---

# Pydantic AI Agent Development

Build typed Pydantic AI agents deliberately:

1. Define the agent's user workflow, model/provider boundary, dependencies, tools, structured output type, and failure semantics before writing prompts.
2. Keep tool inputs and outputs typed, validate untrusted data at the boundary, and make retries, timeouts, model fallbacks, and side effects explicit.
3. Separate instructions, business logic, model settings, and provider credentials; load secrets from the environment or a secret manager, never from prompts or source.
4. Use dependency injection for application services and test doubles; cover tool authorization, malformed outputs, provider errors, retries, and idempotency.
5. Exercise deterministic paths with Pydantic AI test models or model overrides, then add focused live-provider checks and usage/cost observability where appropriate.
6. Document model assumptions, output schemas, safety boundaries, and compatibility expectations for each deployment target.

Do not treat a successful sample response as proof that an agent is safe, typed, deterministic, or production-ready.
