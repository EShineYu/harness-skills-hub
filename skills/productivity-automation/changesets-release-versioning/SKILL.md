---
name: changesets-release-versioning
description: Use when configuring, reviewing, debugging, or operating Changesets release workflows for monorepos, package versioning, changelogs, publishing, prereleases, and release pull requests.
---

# Changesets Release Versioning

Use this workflow for Changesets releases:

1. Identify publishable packages, private packages, package-manager workspace rules, registry access, branch protection, release pull-request flow, and tag ownership.
2. Review changeset intent, package dependency graph, version ranges, fixed or linked groups, ignored packages, changelog policy, and generated release plan together.
3. Verify CI credentials, provenance or signing settings, registry permissions, publish access, and idempotent handling of already-published versions.
4. Exercise the narrowest supported status or versioning check, including prerelease mode and snapshot behavior when those channels are in scope.
5. Before publishing, verify the generated versions, release notes, affected packages, artifacts, tags, and post-publish validation plan.

Do not publish generated versions solely because a release pull request is green; inspect the release plan and package ownership first.
