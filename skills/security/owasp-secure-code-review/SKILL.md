---
name: owasp-secure-code-review
description: Use when security-reviewing web, backend, API, authentication, data-handling, or deployment code using concrete OWASP cheat-sheet guidance.
---

# OWASP Secure Code Review

Use this workflow for security reviews:

1. Define assets, trust boundaries, actors, entry points, and the data flows affected by the change.
2. Check authentication, authorization, input validation, output encoding, secrets, sessions, cryptography, SSRF, injection, logging, and dependency boundaries.
3. Tie each finding to an observable code or configuration path, explain exploitability and impact, and propose a concrete mitigation or test.
4. Prefer the applicable OWASP cheat sheet and project conventions over generic checklist claims; separate confirmed issues from assumptions.
5. Re-run focused security tests or static checks and report remaining environment, threat-model, or specialist-review gaps.
