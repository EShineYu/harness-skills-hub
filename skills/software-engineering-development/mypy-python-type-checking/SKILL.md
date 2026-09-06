---
name: mypy-python-type-checking
description: Use when configuring, running, or fixing mypy static type checks in Python projects, including strictness, imports, generics, stubs, and CI failures.
---

# Mypy Python Type Checking

1. Identify the supported Python versions, package layout, build backend, type-checking entry points, and whether the project uses inline annotations, stubs, or generated code.
2. Start from the project's existing mypy configuration and incremental mode; make strictness changes per package or migration stage instead of enabling broad flags blindly.
3. Classify errors by import resolution, untyped boundaries, nullability, generics, protocol compatibility, third-party stubs, or incorrect application logic before choosing a fix.
4. Prefer accurate annotations, narrow adapters, and maintained type stubs over `Any`, blanket ignores, or disabling error codes globally.
5. Run the configured mypy command and focused tests, then report checked targets, config assumptions, remaining ignores, and runtime behavior that types cannot prove.

Never silence an error with an unscoped `# type: ignore` unless its exact error code and a justified expiry or ownership path are recorded.
