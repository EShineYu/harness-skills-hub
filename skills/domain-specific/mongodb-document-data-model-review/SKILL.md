---
name: mongodb-document-data-model-review
description: Use when designing, reviewing, migrating, or troubleshooting MongoDB document schemas, indexes, aggregation pipelines, transactions, replication, and operational behavior.
---

# MongoDB Document Data Model Review

1. Map access patterns, document ownership, cardinality, growth limits, consistency needs, shard or replica topology, and retention before changing a collection schema.
2. Choose embedding versus referencing deliberately; define validation, `_id` strategy, immutable fields, schema-version migration, and compatibility with existing readers and writers.
3. Design indexes from measured query shapes and sort/selectivity requirements; inspect explain plans, write amplification, memory use, and index build impact.
4. Review aggregation stages, pagination, transactions, retryable writes, read/write concerns, and change streams for correctness under duplicates, retries, failover, and lag.
5. Verify backups, restore drills, redaction, credentials, network boundaries, and observability before production changes; document rollback and data repair scope.

Do not add indexes without workload evidence, grow unbounded arrays, assume transactions remove modeling trade-offs, or run migrations without a resumable and verified recovery plan.
