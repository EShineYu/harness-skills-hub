---
name: sops-secrets-management
description: Use when designing, reviewing, or operating SOPS-encrypted configuration and secrets with age, KMS, or PGP keys.
---

# SOPS Secrets Management

1. Classify each secret, owner, environment, rotation interval, and recovery path before choosing age, cloud KMS, or PGP recipients.
2. Keep `.sops.yaml` rules narrow and reviewable; separate development, staging, and production recipients and deny broad personal keys in shared repositories.
3. Encrypt files before commit, restrict plaintext lifetime and file permissions, and prevent decrypted values from appearing in logs, prompts, artifacts, or shell history.
4. In CI, use short-lived workload identity and explicit decrypt boundaries; validate that only the intended job and fields can be read.
5. Test rotation, revocation, backup, and rollback with a non-production fixture, then audit repository history and access logs for accidental plaintext exposure.

Do not treat an encrypted blob as safe when its key policy or plaintext handling is uncontrolled.
