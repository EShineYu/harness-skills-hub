---
name: commitlint-commit-message-validation
description: Use when designing, reviewing, or repairing commit-message conventions and commitlint configuration across local hooks and CI.
---

# Commitlint Commit Message Validation

Use this workflow for commit-message policy changes:

1. Identify the repository's commit convention, parser preset, scopes, release tooling, hooks, and CI entry points before editing rules.
2. Keep rules explicit and narrowly scoped; align header length, type, scope, subject, body, footer, and ignored commits with the project's release policy.
3. Check configuration resolution, package-manager scripts, hook wiring, changed-file ranges, and CI annotations so local and remote validation behave consistently.
4. Test representative valid and invalid messages, including merge/revert commits and breaking-change footers, and report any migration or developer-experience impact.
