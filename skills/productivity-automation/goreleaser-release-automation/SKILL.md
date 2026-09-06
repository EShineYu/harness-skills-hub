---
name: goreleaser-release-automation
description: Use when designing, reviewing, debugging, or operating GoReleaser release configuration for Go binaries, archives, packages, checksums, signing, changelogs, and publishing.
---

# GoReleaser Release Automation

1. Confirm the release tag, module path, supported platforms, version injection, build matrix, artifact naming, package targets, signing requirements, and publication destinations.
2. Keep `.goreleaser` configuration deterministic and version-controlled; pin build assumptions and avoid implicit host-specific tools or credentials.
3. Run `goreleaser check` and a snapshot build before publishing; inspect binary metadata, archives, checksums, package contents, and changelog selection.
4. Separate dry-run, snapshot, and publishing paths, and make each target's token, signing key, and repository permission explicit without logging secrets.
5. Verify the released immutable artifacts on every intended platform and retain the tag, config revision, checksums, and rollback or yanking procedure.

Never publish or overwrite a release, tag, package, or checksum manifest without explicit authorization and a verified target repository.
