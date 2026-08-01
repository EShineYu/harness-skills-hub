---
name: uv-python-environment-management
description: Use when setting up, repairing, or reviewing Python environments, dependency locks, virtualenvs, scripts, or packaging workflows that use uv.
---

# uv Python Environment Management

Use this workflow for Python projects that use uv:

1. Identify the project shape: `pyproject.toml`, `uv.lock`, workspace members, Python version constraints, scripts, and build backend.
2. Preserve the selected package manager. Do not mix `pip`, Poetry, Pipenv, or Conda commands into a uv-managed project unless the repository already requires that bridge.
3. Prefer locked and reproducible commands: `uv sync --locked`, `uv run`, `uv lock`, and project-local virtual environments.
4. Check dependency groups, optional extras, tool configuration, and workspace package boundaries before changing dependencies.
5. Verify with the smallest project command that proves the workflow: usually `uv sync --locked`, then `uv run <lint|test|build>`.
6. Report any unverified Python version, platform marker, private index, or lockfile update assumptions.

Do not delete or regenerate `uv.lock` unless the requested dependency change requires it.
