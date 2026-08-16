---
name: semantic-release-automation
description: Use when configuring, reviewing, debugging, or operating Semantic Release automated versioning, changelogs, Git tags, package publishing, and CI release workflows.
---

# Semantic Release Automation

Use this workflow for Semantic Release changes:

1. Identify the release branches, commit convention, package manager, registry, CI provider, protected tags, and token scopes.
2. Trace plugin order, analyzed commits, generated notes, release rules, publish assets, provenance settings, and failure notifications.
3. Keep versioning rules and branch channels explicit; verify prerelease, maintenance, and dry-run behavior before publishing.
4. Limit release credentials to the required repository and registry permissions, and keep them out of logs and generated artifacts.
5. Validate with the narrowest supported dry run or a disposable release target, then report any provider-only behavior not exercised.

Do not create, move, or publish a release based only on a locally inferred version.
