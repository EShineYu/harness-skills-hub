---
name: dependency-renovation-review
description: Use when reviewing dependency update pull requests, Renovate configuration, package manager lockfiles, grouped upgrades, and automated update policy.
---

# Dependency Renovation Review

Use this workflow for dependency automation:

1. Identify package managers, lockfiles, grouped updates, and the automation source.
2. Read release notes or changelogs for major and security-sensitive updates.
3. Check lockfile scope so unrelated packages are not pulled in silently.
4. Verify tests that exercise the upgraded runtime, build tool, framework, or transitive security fix.
5. Review Renovate configuration for schedule, grouping, automerge, vulnerability handling, and ignored versions.
6. Recommend pinning, splitting, or staging updates when blast radius is too broad.

Do not merge broad dependency updates solely because CI is green.
