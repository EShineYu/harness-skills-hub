---
name: transformers-llm-integration-review
description: Use when reviewing or repairing Hugging Face Transformers model loading, tokenization, inference, fine-tuning, quantization, evaluation, and deployment integration.
---

# Transformers LLM Integration Review

Use this workflow for Transformers model integration:

1. Identify the task, model family, tokenizer, framework backend, device target, precision, and expected latency or cost.
2. Separate model loading, tokenization, generation parameters, batching, memory use, fine-tuning, and deployment concerns.
3. Check model cards, licenses, required trust settings, revision pinning, and data handling before enabling a model.
4. Review prompts, chat templates, stopping criteria, max tokens, streaming behavior, and deterministic evaluation settings.
5. Treat quantization, adapters, and distributed inference as deployment choices with measured quality and performance tradeoffs.
6. Verify with a small representative fixture, regression metric, or smoke inference path before broad rollout.
7. Report hardware assumptions, model revision, dataset constraints, safety filters, and unverified quality claims.

Do not swap models or change generation defaults without preserving comparable evaluation evidence.
