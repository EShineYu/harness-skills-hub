---
name: ty-python-type-checking
description: Use when configuring, running, migrating, or reviewing Astral ty Python type checking and language-server workflows.
---

# ty Python Type Checking

Use this workflow for Astral ty:

1. Identify the Python version, source roots, virtual environment, packaging tool, generated code, and existing mypy or Pyright policy.
2. Read the project's `pyproject.toml` ty configuration and establish a narrow baseline with `ty check` before changing rules.
3. Resolve import environments, path settings, stubs, optional dependencies, and genuine type errors before adding exclusions or ignores.
4. Migrate incrementally from another checker when needed; preserve the project's public API contracts and runtime behavior while comparing diagnostics.
5. Keep editor, pre-commit, and CI invocations consistent, pin the tool version where reproducibility matters, and document intentional exceptions.
6. Verify with the smallest relevant `ty check` command plus tests for behavior affected by annotations, overloads, protocols, or generated models.

Do not silence a broad package or directory until the missing dependency, incorrect environment, or code defect has been investigated.
