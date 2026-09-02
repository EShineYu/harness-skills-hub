---
name: trufflehog-secret-detection
description: Use when scanning repositories, git history, CI artifacts, cloud storage, or exposed sources with TruffleHog and safely triaging verified credential findings.
---

# TruffleHog Secret Detection

1. Define the authorized scan targets, revision or time range, data-retention rules, and incident contacts before collecting findings.
2. Use verified results and detector context to separate live credentials, revoked samples, test fixtures, generated data, and false positives.
3. Treat a confirmed secret as incident work: restrict exposure, rotate or revoke it, remove reachable copies, and assess repository history and downstream systems.
4. Scope exclusions narrowly and document their reason, owner, and expiry; do not hide a detector or entire path merely to silence a report.
5. Add CI or pre-commit coverage only after defining failure policy, handling of protected findings, and how developers obtain a safe local scan.
6. Re-scan the affected scope after remediation and report detector, location class, verification result, rotation status, and remaining risk without printing secret values.

Do not paste recovered credentials, raw scan artifacts, or verification requests into tickets, logs, commits, or chat.
