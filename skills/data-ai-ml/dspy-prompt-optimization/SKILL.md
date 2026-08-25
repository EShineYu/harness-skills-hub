---
name: dspy-prompt-optimization
description: Use when designing, evaluating, or optimizing DSPy signatures, modules, language-model configuration, datasets, metrics, and compiled programs.
---

# DSPy Prompt Optimization

Use this workflow for DSPy program work:

1. Define the task contract, success metric, safety constraints, model provider, budget, latency target, and train, development, and held-out evaluation splits.
2. Model inputs and outputs with precise signatures; make structured outputs and validation requirements explicit rather than relying on informal prompt wording.
3. Establish a reproducible baseline before applying an optimizer. Record dataset version, model identifier, sampling settings, seed where applicable, and metric implementation.
4. Evaluate optimized programs on held-out examples and inspect failures by category; do not claim improvement from training-set or anecdotal outputs alone.
5. Keep provider credentials, user data, cached completions, and compiled artifacts out of source control unless their handling is approved.
6. Separate offline optimization from online inference configuration and retain a rollback path to the baseline program.

Do not deploy an optimized program solely because its prompt looks better; require measured, relevant evaluation evidence.
