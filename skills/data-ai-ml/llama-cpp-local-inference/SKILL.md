---
name: llama-cpp-local-inference
description: Use when building, configuring, benchmarking, or troubleshooting local LLM/VLM inference with llama.cpp, GGUF models, quantization, backends, llama-server, and OpenAI-compatible APIs.
---

# llama.cpp Local Inference

1. Record model family, GGUF quantization, context length, prompt and generation limits, hardware backend, and target latency before changing a deployment.
2. Choose a compatible model and quantization for available RAM/VRAM; verify tokenizer, chat template, multimodal support, and license before serving it.
3. Build or install reproducibly, select the intended CPU/GPU backend, and expose only the required `llama-cli` or `llama-server` endpoints.
4. Benchmark representative prompts for throughput, first-token latency, memory pressure, context truncation, and output quality instead of relying on a single warm run.
5. Protect local or shared servers with authentication and network boundaries; capture version, model hash, flags, and logs when diagnosing regressions.

Do not download untrusted model files, expose an unauthenticated inference server, or compare models without holding prompts and sampling settings constant.
