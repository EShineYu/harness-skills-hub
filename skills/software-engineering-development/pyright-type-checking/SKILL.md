---
name: pyright-type-checking
description: Use when configuring, running, or fixing Pyright type checks in Python applications, libraries, monorepos, CI workflows, and editor integrations.
---

# Pyright Type Checking

1. Identify Python versions, package roots, virtual environment or interpreter, type-checking mode, source layout, generated code, and CI/editor entry points.
2. Inspect `pyrightconfig.json` or `pyproject.toml`; keep include, exclude, execution environments, stub paths, and diagnostic overrides explicit and narrow.
3. Fix type contracts at their boundary: model optional values, protocols, overloads, generics, narrowing, and third-party stubs without weakening unrelated checks.
4. Treat `Any`, broad ignores, and `# type: ignore` as exceptions; document the concrete upstream or runtime limitation and scope each suppression to one diagnostic.
5. Run the repository's Pyright command and focused tests, then report Python-version assumptions, ignored diagnostics, unavailable stubs, and unverified runtime paths.
