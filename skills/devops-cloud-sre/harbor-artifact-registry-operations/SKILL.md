---
name: harbor-artifact-registry-operations
description: Use when designing, reviewing, or operating Harbor projects, repositories, robot accounts, replication, retention, vulnerability scanning, signing, and image promotion.
---

# Harbor Artifact Registry Operations

Use this workflow for Harbor registry work:

1. Map projects, repositories, artifact types, image tags and digests, robot-account scope, replication targets, retention policies, scanners, and signing requirements before changing access or promotion.
2. Use immutable digests and explicit source-to-destination promotion rules for releases; do not treat a mutable tag as sufficient deployment provenance.
3. Keep robot tokens and registry credentials in approved secret stores, restrict project permissions to the required actions, and rotate compromised credentials promptly.
4. Review scan results, CVE exceptions, signatures, SBOM availability, replication lag, and retention effects separately; make accepted risk and expiry explicit.
5. Test a representative authenticated pull or push and the consuming deployment path without leaking authorization headers or private image metadata.
6. Report affected projects and artifacts, policy changes, validation evidence, rollback options, and outstanding supply-chain risk.

Never disable retention, signing, or vulnerability gates globally just to unblock an image promotion.
