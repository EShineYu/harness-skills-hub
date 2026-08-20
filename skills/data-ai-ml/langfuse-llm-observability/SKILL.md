---
name: langfuse-llm-observability
description: Use when configuring, reviewing, or investigating Langfuse traces, generations, prompt versions, datasets, evaluations, LLM costs, experiments, or production AI quality.
---

# Langfuse LLM Observability

Use this workflow for Langfuse-enabled AI applications:

1. Identify the application version, SDK integration, project boundary, environments, trace hierarchy, prompt source, model providers, and evaluation goals.
2. Trace an interaction from user input through spans, generations, tool calls, retrieval, output, cost, latency, and quality signals.
3. Keep trace names, session or user identifiers, metadata, prompt versions, model parameters, and dataset references stable enough for comparison.
4. Review sampling, token and cost capture, retention, access control, PII redaction, and environment separation before increasing telemetry collection.
5. Tie prompt changes and model changes to explicit evaluation datasets, scoring criteria, baselines, and rollout or rollback decisions.
6. Validate a representative trace, generation details, prompt lookup, and evaluation result in the intended environment when available.
7. Report measurement coverage, data-quality gaps, evaluation assumptions, privacy risks, and any unverified production behavior.

Do not compare quality or cost metrics across changed datasets, prompts, models, or sampling policies without recording those differences.
