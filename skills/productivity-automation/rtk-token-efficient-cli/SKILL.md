---
name: rtk-token-efficient-cli
description: Use when reducing AI coding-agent context cost by selecting concise, safe CLI output and preserving the evidence needed for decisions.
---

# RTK Token-Efficient CLI

1. Identify the smallest command and output fields that answer the question; prefer structured or summarized output over full logs.
2. Keep commands reproducible and inspectable, using RTK or equivalent filtering without hiding errors, exit codes, or relevant context.
3. Escalate to raw output when summaries omit evidence, when debugging failures, or when output fidelity matters.
4. Avoid broad recursive scans and repeated network calls; narrow paths, time windows, and query predicates first.
5. Record the exact command, filters, and limitations when reporting conclusions from reduced output.

Do not optimize token count by discarding security warnings, failed steps, or data required to verify the result.
