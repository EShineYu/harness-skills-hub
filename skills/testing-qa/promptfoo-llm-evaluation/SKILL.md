---
name: promptfoo-llm-evaluation
description: Use when creating repeatable prompt, model, tool-use, or agent evaluations with Promptfoo before releasing an LLM feature.
---

# Promptfoo LLM Evaluation

1. Define the task, model and tool configuration, fixed test data, expected behaviors, and explicit pass/fail assertions before evaluating.
2. Cover happy paths, known regressions, malformed inputs, safety boundaries, tool failures, and provider or model-version variance.
3. Keep evaluators proportionate to the claim: use deterministic assertions where possible and review judge-based results with sampled evidence.
4. Compare candidates against a versioned baseline; report quality, latency, cost, and safety trade-offs separately.
5. Redact credentials and sensitive fixtures, and require explicit approval before red-team tests can call live systems or destructive tools.

Do not promote a prompt from a small passing sample without recording uncovered risks and variance.
