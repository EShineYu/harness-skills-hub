---
name: swe-agent-issue-resolution
description: Use when turning a repository issue into a bounded, tested, and reviewable code change with SWE-agent-style workflows.
---

# SWE-agent Issue Resolution

1. Read repository instructions, issue context, dependencies, tests, and working-tree state before granting an agent any edit or command capability.
2. Convert the issue into a minimal reproduction, acceptance criteria, and a bounded plan; keep credentials, network access, and destructive commands behind explicit approval.
3. Let the agent inspect relevant code and implement the smallest coherent patch, preserving logs and commands so another engineer can reproduce the reasoning.
4. Run focused tests first, then the relevant broader checks; inspect the complete diff for regressions, secret exposure, unsafe dependencies, and unrelated edits.
5. Record unresolved failures, assumptions, rollback steps, and evidence before accepting the change.

Do not treat an agent-generated patch or a passing single test as proof that the issue is fixed.
