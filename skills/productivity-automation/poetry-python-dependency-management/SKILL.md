---
name: poetry-python-dependency-management
description: Use when managing Python dependencies, packaging, virtual environments, lockfiles, project metadata, publishing, or CI workflows with Poetry.
---

# Poetry Python Dependency Management

1. Establish supported Python versions, package boundaries, dependency groups, sources, build backend, and deployment targets before editing `pyproject.toml` or `poetry.lock`.
2. Make version ranges, markers, optional extras, path or VCS dependencies, and lockfile provenance explicit; resolve and review the complete transitive change.
3. Keep source layout, package inclusion, scripts, README metadata, license files, and wheel/sdist contents consistent with the published contract.
4. Recreate the environment from the lockfile in CI, run lint/type/test/build checks, and verify behavior on each supported Python version and platform.
5. Treat repository credentials, private indexes, publishing tokens, and lockfile updates as sensitive, auditable changes with a rollback path.

Do not mix package-manager authority, commit credentials, loosen constraints merely to force resolution, or publish an artifact without inspecting its metadata and contents.
