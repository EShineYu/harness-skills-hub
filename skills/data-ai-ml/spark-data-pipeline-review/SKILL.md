---
name: spark-data-pipeline-review
description: Use when building, reviewing, or debugging Apache Spark batch or Structured Streaming pipelines, including schemas, joins, partitions, state, checkpoints, and writes.
---

# Spark Data Pipeline Review

Use this workflow for Spark changes:

1. Identify Spark version, batch or streaming mode, input and output formats, schema evolution, delivery guarantees, and the pipeline's lineage.
2. Inspect transformations, joins, aggregations, shuffles, partitioning, skew, caching, serialization, and resource assumptions.
3. For Structured Streaming, review watermarks, state growth, triggers, checkpoint locations, replay behavior, and sink semantics instead of assuming exactly-once behavior.
4. Check malformed data, late data, retries, overwrite or append modes, atomicity, observability, and cost-sensitive execution plans.
5. Run focused data-contract, correctness, and representative-scale tests, then report any cluster-only performance or durability risk.
