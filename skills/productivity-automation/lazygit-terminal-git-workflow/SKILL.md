---
name: lazygit-terminal-git-workflow
description: Use when planning, reviewing, or operating repository changes through Lazygit, including staged files, commits, branches, worktrees, stashes, conflicts, and remotes.
---

# Lazygit Terminal Git Workflow

Use this workflow for Lazygit-assisted Git work:

1. Inspect repository status, worktree, branch, remote, stash, and protected-branch context before selecting files or issuing mutations.
2. Separate staged, unstaged, untracked, and generated changes; stage only an intentional, reviewable change set and inspect the diff before committing.
3. Treat rebases, resets, force pushes, branch deletion, and conflict resolution as high-risk operations; establish the target revision and recovery path first.
4. Verify the resulting commit, branch relation, remote destination, and CI-relevant files with Git rather than assuming the terminal UI applied the intended operation.
5. Report the selected files, commands or UI actions, resulting revision, remote state, and any unpushed or unresolved work.

Never discard, force-push, or rewrite shared history without explicit authorization and a confirmed recovery plan.
