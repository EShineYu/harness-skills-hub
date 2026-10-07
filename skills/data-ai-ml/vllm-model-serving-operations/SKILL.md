---
name: vllm-model-serving-operations
description: Use when deploying, tuning, or troubleshooting vLLM-based LLM inference services with safe capacity, compatibility, and observability checks.
---

# vLLM Model Serving Operations

1. Identify the exact model revision, tokenizer, chat template, hardware topology, context limits, concurrency target, and client API contract.
2. Start with conservative memory and batching settings, then measure throughput, latency, queueing, and out-of-memory behavior under representative load.
3. Validate streaming, tool-call or structured-output behavior, cancellation, error responses, and model-specific prompt formatting before rollout.
4. Pin artifacts, separate test and production endpoints, publish health and capacity signals, and set bounded request and token limits.
5. Protect model access, prompts, API keys, and telemetry; record operational changes with a rollback path.

Do not infer production capacity from a single short benchmark or expose a model server without authentication and resource limits.
