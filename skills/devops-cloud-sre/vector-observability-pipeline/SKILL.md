---
name: vector-observability-pipeline
description: Use when designing, operating, or troubleshooting Vector observability pipelines for logs, metrics, and traces.
---

# Vector Observability Pipeline

1. Map each source, transform, buffer, sink, delivery guarantee, and ownership boundary before changing a pipeline.
2. Validate schemas, timestamps, cardinality, encoding, backpressure, retries, batching, and disk or memory limits.
3. Protect secrets and personal data while preserving correlation fields needed for incident investigation.
4. Test representative events and failure modes, including sink outages, malformed records, restarts, and replay behavior.
5. Measure throughput, latency, drop or retry counts, and resource usage; document rollback and data-loss trade-offs.

Do not assume a green process means events are delivered correctly end to end.
