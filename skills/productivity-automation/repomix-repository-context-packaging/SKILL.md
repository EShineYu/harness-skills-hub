---
name: repomix-repository-context-packaging
description: Use when packaging a repository into AI-friendly context with Repomix, including include/ignore rules, secret exclusion, token budgets, and reproducible outputs.
---

# Repomix Repository Context Packaging

1. Define the task, repository roots, intended client, token budget, output format, and whether generated context may leave the local machine.
2. Configure include and ignore patterns narrowly; exclude credentials, private keys, build outputs, dependencies, generated files, and unrelated repositories.
3. Preserve file paths and source boundaries, choose a stable compression or output mode, and record the Repomix version and configuration used.
4. Inspect the generated bundle for secrets, truncation, stale artifacts, and accidental scope expansion before giving it to an agent or external service.
5. Report inputs, exclusions, output path, size/token estimate, redaction checks, and the exact consumer workflow.

Never package secrets, production data, or an entire home directory into an AI context bundle.
