---
name: uv-python-workspace-management
description: Use when setting up, reviewing, or repairing Python projects that use uv for dependencies, lockfiles, virtual environments, workspaces, scripts, and packaging.
---

# uv Python Workspace Management

Use this workflow for Python project management with uv:

1. Identify whether the project uses `pyproject.toml`, `uv.lock`, workspaces, dependency groups, scripts, or legacy requirements files.
2. Preserve lockfile intent and package boundaries before changing dependency declarations.
3. Prefer `uv` commands that update the smallest necessary dependency set and keep reproducibility visible.
4. Check interpreter constraints, optional dependencies, build backends, editable installs, and CI cache assumptions.
5. Avoid mixing package managers unless the migration boundary is documented.
6. Verify with the project's install, lock, test, and packaging commands where available.
7. Report unresolved dependency conflicts, unsupported Python versions, and lockfile drift.

Do not delete an existing lockfile or virtual environment convention without proving the replacement workflow.
