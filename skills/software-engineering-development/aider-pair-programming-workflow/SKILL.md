---
name: aider-pair-programming-workflow
description: Use when planning, editing, testing, or reviewing repository changes with Aider and its repository-aware pair-programming workflow.
---

# Aider Pair Programming Workflow

Use Aider with an explicit, reviewable loop:

1. Identify the repository instructions, branch, working-tree state, model/provider, and Aider configuration before opening a write session.
2. Start with a narrow repository map and the smallest relevant file set; choose ask, architect, or code mode deliberately and state the intended change.
3. Keep edits scoped and incremental, preserve existing conventions, and use git checkpoints so every generated change is inspectable.
4. Run targeted tests, linters, type checks, and the application path affected by the edit; record commands, failures, and unverified assumptions.
5. Review the complete diff, secrets exposure, generated files, and merge conflicts before committing or handing the change back.

Do not let Aider run destructive commands, broaden file scope, or treat a model suggestion as approval for an irreversible action.
