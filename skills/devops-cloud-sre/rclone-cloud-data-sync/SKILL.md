---
name: rclone-cloud-data-sync
description: Use when designing, reviewing, debugging, or operating rclone transfers, syncs, mounts, remotes, filters, encryption, and cloud-storage automation.
---

# rclone Cloud Data Sync

1. Identify source and destination semantics, ownership, retention, provider limits, consistency model, and whether the operation is copy, sync, move, or mount.
2. Store remote credentials in protected config or secret injection, use crypt or approved server-side encryption, and keep logs free of tokens and private paths.
3. Make filters, checksums, metadata, retries, bandwidth limits, transfers, timeouts, deletes, and dry-run behavior explicit before mutating a destination.
4. Reproduce failures with the same backend, flags, object size, network path, and concurrency; compare listings, hashes, metadata, and provider errors.
5. Validate with dry runs, sampled restores, integrity checks, lifecycle monitoring, and a tested recovery path for partial or accidental deletion.

Do not run `sync` or `move` without a reviewed dry run, assume listings are atomic across providers, or expose an rclone remote through an unsecured mount or web endpoint.
