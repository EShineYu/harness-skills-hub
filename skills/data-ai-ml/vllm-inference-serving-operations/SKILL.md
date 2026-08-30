---
name: vllm-inference-serving-operations
description: Use when configuring, reviewing, benchmarking, or troubleshooting vLLM inference and model-serving deployments.
---

# vLLM Inference Serving Operations

1. Record the model revision, license, tokenizer, hardware topology, driver/runtime versions, expected traffic, quality target, and capacity budget before selecting serving flags.
2. Size model length, parallelism, batching, cache use, and concurrency from measured memory and latency limits; distinguish an out-of-memory symptom from scheduler or upstream backpressure.
3. Keep model access credentials and client tokens out of command history, configuration samples, logs, and prompts; scope serving endpoints and administrative access separately.
4. Benchmark realistic prompt and output distributions, including cold start, queue saturation, streaming, cancellation, and error responses; compare against a recorded baseline.
5. Monitor GPU memory, queue time, token throughput, tail latency, errors, and model-load health. Roll back on a measurable regression instead of tuning by anecdote.

Do not extrapolate production capacity from a single short-prompt benchmark.
