---
name: minio-object-storage-review
description: Use when designing, reviewing, debugging, or operating MinIO object storage, including buckets, access policies, replication, lifecycle, TLS, authentication, and S3-compatible client integration.
---

# MinIO Object Storage Review

Use this workflow for MinIO work:

1. Identify the MinIO version, deployment topology, storage backend, TLS, authentication boundary, bucket layout, replication, and S3-compatible clients before changing storage resources.
2. Trace object operations from client to bucket: authentication, signing, ACL/policy evaluation, bucket policies, versioning, locking, lifecycle, and replication.
3. Keep bucket names, object keys, retention, replication, access policies, and data lifecycle explicit and auditable.
4. Review credential hygiene, encryption, public exposure, erasure-code count, disk health, and versioning/delete protection before broadening access.
5. Validate with targeted `mc` or S3 API checks, policy simulations, and small data copies before production migration.
6. Report replication lag, retention gaps, public bucket exposure, unverified disaster-recovery, and untested client behaviors separately.

Do not create, delete, expose, or replicate buckets, credentials, or policies without explicit authorization.
