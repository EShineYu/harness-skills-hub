---
name: nushell-shell-automation
description: Use when designing, reviewing, or debugging structured shell automation with Nushell, including pipelines, typed data, tables, modules, environment handling, and cross-platform scripts.
---

# Nushell Shell Automation

1. Model command output as structured data; inspect columns, types, nulls, and errors before composing a pipeline or exporting text.
2. Separate pipeline data from side effects, make paths and environment variables explicit, and prefer modules or reusable commands over copied one-liners.
3. Quote external arguments carefully, handle platform differences, and preserve exit status when bridging Nushell with POSIX commands or CI runners.
4. Validate schema-changing transformations with representative fixtures, stable sorting, explicit joins, and round-trip checks for JSON, YAML, CSV, or tables.
5. Make scripts reproducible by pinning dependencies, documenting Nushell versions, and testing failure paths, cleanup, and partial output.

Do not pipe untrusted strings into shell execution, assume table columns always exist, or hide external command failures behind a successful final pipeline.
