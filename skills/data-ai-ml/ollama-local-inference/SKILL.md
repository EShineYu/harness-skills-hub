---
name: ollama-local-inference
description: Use when designing, reviewing, debugging, or operating Ollama local inference, model pulls, runtimes, OLLAMA_HOST/API configuration, embeddings, quantization, memory limits, and client integration.
---

# Ollama Local Inference

Use this workflow for Ollama work:

1. Identify the Ollama version, host address, model set, quantization, context length, memory limits, authentication boundary, and intended client integration before changing configuration.
2. Trace a request from client to model: runtime startup, model pull, warm-up, prompt formatting, sampling, embeddings, tool calling, and response streaming.
3. Keep model references explicit and reproducible: pinned tags or digests, quantization, temperature, context window, stop sequences, and expected latency.
4. Review storage, memory, concurrency, GPU/CPU placement, env vars, API endpoints, proxies, and observability in the smallest realistic deployment.
5. Validate with targeted API calls, model metadata checks, benchmark prompts, and failure-mode tests before relying on production behavior.
6. Report unsupported features, quantization loss, context overflow, cold-start latency, resource contention, and untested client behavior separately.

Do not pull, serve, expose, or delete models or change runtime environment variables without explicit authorization and a rollback plan.
