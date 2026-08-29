---
name: just-task-automation
description: Use when creating, reviewing, or maintaining justfile recipes for repeatable local development and project automation.
---

# just Task Automation

1. Map the task inputs, prerequisites, outputs, failure behavior, and safe rerun expectations before adding a recipe.
2. Keep recipes small and composable, give parameters explicit defaults, and make destructive actions opt-in rather than the default recipe behavior.
3. Choose shell syntax that matches the repository platforms, quote paths and user input, and pass secrets through the environment instead of committing them.
4. Verify discovery and expansion with just --list and just --show, then run representative success and failure paths from a clean working directory.
5. Document required tools, environment variables, generated files, and any recipes that contact external systems.

Do not turn a convenience recipe into an implicit deploy, delete, or credential-export operation.
