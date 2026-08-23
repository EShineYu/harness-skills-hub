---
name: agentic-code-review-workflow
description: Use when performing an evidence-based AI-assisted review of a Git diff or file set with deterministic scope selection and actionable line-level findings.
---

# Agentic Code Review Workflow

Use this workflow for AI-assisted code review:

1. Identify the review goal, changed range, generated or vendored paths, ownership boundaries, test surface, and security-sensitive entry points.
2. Build the review scope deterministically from the diff and related configuration; group coupled files so behavior is reviewed in context.
3. Prioritize correctness, data loss, security, concurrency, compatibility, and operational regressions before style or optional refactors.
4. Trace each suspected defect from reachable input or state through the changed behavior to a concrete failure outcome.
5. Record only findings with a precise location, severity, reproduction precondition, and an explanation of why the current code is wrong.
6. Separate verified defects from questions, assumptions, and untested risk; do not present generic advice as a blocking finding.
7. Run the narrowest relevant checks or state why they were not run, then summarize reviewed scope, excluded paths, and residual risk.

Do not send repository code to an external model or enable model-backed review tooling without confirming the project's data-handling policy.
