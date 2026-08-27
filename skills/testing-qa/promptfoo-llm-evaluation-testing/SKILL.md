---
name: promptfoo-llm-evaluation-testing
description: Use when evaluating prompts, agents, or RAG systems with promptfoo across quality, regression, safety, and red-team checks.
---

# Promptfoo LLM Evaluation Testing

1. Define task success, reference examples, model/provider matrix, safety risks, and budget before writing an eval.
2. Keep prompts, test cases, providers, assertions, and thresholds versioned and reproducible.
3. Cover representative successes, failures, adversarial inputs, retrieval gaps, tool misuse, and sensitive-data leakage.
4. Compare changes against a baseline; separate quality, latency, cost, and safety regressions instead of one blended score.
5. Run focused local checks, then CI or scheduled evaluations, and retain enough evidence to explain failures.

Do not promote a prompt or agent based on a small cherry-picked sample or an unreviewed model score.
