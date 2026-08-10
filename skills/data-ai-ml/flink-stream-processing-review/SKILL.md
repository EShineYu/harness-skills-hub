---
name: flink-stream-processing-review
description: Use when building, reviewing, or debugging Apache Flink DataStream or Table API pipelines, including event time, watermarks, state, checkpoints, windows, and sinks.
---

# Flink Stream Processing Review

Review Flink changes for data correctness and operational recovery:

1. Identify the Flink version, API, execution mode, source and sink contracts, partitioning, schema evolution, and delivery requirement.
2. Check event-time assignment, watermark strategy, idle partitions, windows, allowed lateness, late-event handling, and timestamp timezone assumptions.
3. Review keyed state, state TTL, timers, checkpoint interval and storage, savepoints, rescaling, upgrades, and replay behavior.
4. Inspect joins, aggregates, backpressure, parallelism, skew, serialization, connector guarantees, and external side effects.
5. Test representative out-of-order, duplicate, late, failed, and restart cases; state the exact guarantee established by the source-to-sink path.

Do not describe a pipeline as exactly-once unless its source, checkpointing, and sink behavior establish it end to end.
