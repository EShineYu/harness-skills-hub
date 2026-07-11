---
name: ruff-python-quality
description: Use when improving Python code quality with Ruff linting, formatting, import cleanup, rule selection, autofix review, pyproject configuration, or CI enforcement.
---

# Ruff Python Quality

Use Ruff to improve Python quality without hiding behavior changes:

1. Identify the target package, Python version, existing formatter/linter setup, and CI command.
2. Read `pyproject.toml`, `ruff.toml`, or setup config before changing rules or applying fixes.
3. Separate safe formatting/import cleanup from semantic lint fixes that can alter behavior.
4. Check rule ignores, per-file ignores, preview rules, line length, target version, namespace packages, and generated files.
5. Validate with `ruff check`, `ruff format --check`, and focused tests when autofixes touch executable code.
6. Report which fixes were mechanical, which required judgment, and which warnings remain intentionally ignored.

Do not run broad autofix and call it done without reviewing behavior-sensitive changes.
