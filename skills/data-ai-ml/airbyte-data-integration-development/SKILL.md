---
name: airbyte-data-integration-development
description: Use when designing, reviewing, implementing, or operating Airbyte sources, destinations, connectors, syncs, schemas, transformations, and data-quality recovery.
---

# Airbyte Data Integration Development

1. Define source ownership, destination contract, sync mode, primary keys, cursor fields, schema evolution policy, expected volume, latency target, and downstream consumers before changing a connection.
2. Validate connector credentials, network access, rate limits, incremental state, namespaces, field selection, and destination permissions in a controlled environment.
3. Choose full refresh, append, deduped history, or CDC deliberately; verify that the selected mode preserves correctness through retries, backfills, deletes, and late-arriving records.
4. Treat connector configuration, schemas, transformations, and schedules as versioned artifacts; document compatibility and rollback before promotion.
5. Inspect sync logs, emitted records, state checkpoints, destination counts, freshness, schema drift, and duplicate behavior after a representative run.

Never launch a broad backfill, reset state, or overwrite a destination without confirming the target scope, downstream effects, and recovery plan.
