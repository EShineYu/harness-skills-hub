---
name: restic-backup-recovery
description: Use when designing, reviewing, testing, or operating Restic repositories, backup policies, snapshots, retention, integrity checks, and recovery procedures.
---

# Restic Backup Recovery

Use this workflow for Restic backup and recovery work:

1. Identify the repository backend, credential source, encryption-key custody, source paths, excludes, ownership, retention objective, and recovery owner before running a backup policy.
2. Keep repository credentials and passwords out of shell history, logs, CI output, commits, and screenshots; use the approved secret-delivery mechanism.
3. Validate snapshots, backup exit status, retention rules, repository locks, and integrity checks independently; a successful upload alone is not proof of recoverability.
4. Exercise a scoped restore into an isolated destination and compare permissions, symlinks, metadata, and representative application data before relying on a policy.
5. Run destructive cleanup or prune operations only with an understood retention impact, sufficient repository space, and a tested recovery point.
6. Report backup scope, snapshot IDs, verification evidence, restore evidence, retention impact, and remaining recovery risks.

Never expose repository keys or delete snapshots merely to reduce storage cost without verifying the recovery objective.
