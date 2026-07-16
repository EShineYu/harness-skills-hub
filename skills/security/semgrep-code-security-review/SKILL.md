---
name: semgrep-code-security-review
description: Use when reviewing code, pull requests, or dependency changes for security issues with Semgrep-style static analysis rules and evidence-backed findings.
---

# Semgrep Code Security Review

Use this workflow for security-focused static review:

1. Identify the changed languages, frameworks, entry points, and trust boundaries.
2. Run the project's existing security or Semgrep checks when available.
3. If Semgrep is not configured, inspect code against Semgrep-style rules: tainted input, injection, auth bypass, secret exposure, insecure deserialization, SSRF, path traversal, unsafe crypto, and missing validation.
4. Treat every finding as a hypothesis until it is tied to a reachable path and concrete source/sink evidence.
5. Prefer minimal, local fixes that remove the unsafe flow or add validation at the boundary.
6. Report severity, affected files, exploit preconditions, fix, and tests or commands used to verify.

Do not report generic security advice as a finding unless it is grounded in reachable code.
