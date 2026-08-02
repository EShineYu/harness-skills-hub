---
name: ruff-python-quality-review
description: Use when reviewing or repairing Python linting, formatting, import sorting, Ruff configuration, pre-commit hooks, and safe auto-fix workflows.
---

# Ruff Python Quality Review

Use this workflow for Python code-quality work with Ruff:

1. Identify the project's Python versions, package layout, existing linters, formatter, and `ruff` configuration.
2. Separate formatting issues, lint violations, import ordering, typing-adjacent rules, and unsafe fixes.
3. Prefer project-local configuration changes over broad command-line exceptions or per-file ignores.
4. Apply auto-fixes only after checking whether the rule is safe for the codebase and tests cover the affected behavior.
5. Keep compatibility with existing tools such as Black, isort, Flake8, pre-commit, CI, and editor integrations.
6. Verify with the narrowest Ruff command and the related tests or typecheck when fixes can affect behavior.
7. Report remaining ignores, unsupported rules, and any rules that need team policy decisions.

Do not replace project lint policy wholesale unless the migration plan and blast radius are explicit.
