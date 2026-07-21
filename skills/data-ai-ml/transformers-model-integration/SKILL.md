---
name: transformers-model-integration
description: Use when integrating, reviewing, or debugging Hugging Face Transformers models, tokenizers, pipelines, inference code, fine-tuning, checkpoints, generation settings, evaluation, or deployment.
---

# Transformers Model Integration

Use Transformers with explicit model, tokenizer, runtime, and evaluation contracts:

1. Identify the task, model checkpoint, tokenizer, framework backend, device, precision, and expected input/output shape.
2. Review preprocessing, batching, truncation, padding, special tokens, generation parameters, and postprocessing together.
3. Track model licenses, weights source, revision pinning, cache behavior, offline mode, and supply-chain boundaries.
4. For fine-tuning, check dataset splits, metrics, seeds, checkpoints, evaluation leakage, and reproducibility settings.
5. For deployment, verify latency, memory, quantization, fallback behavior, safety filters, and observability.
6. Validate with representative prompts or fixtures and record model/version evidence with results.

Do not change models, tokenizers, or generation defaults without documenting the behavioral impact.
