---
name: cognee-agent-memory-engineering
description: Use when designing, reviewing, or operating Cognee knowledge-graph memory, ingestion, retrieval, evaluation, data isolation, and deletion workflows for AI agents.
---

# Cognee Agent Memory Engineering

1. Define the retrieval task, owner, source authority, data classification, tenant or user boundary, freshness expectation, and deletion obligation before ingesting any memory.
2. Separate raw source content, extracted entities, graph relationships, embeddings, summaries, and agent-visible memory so each layer has a traceable provenance and lifecycle.
3. Use stable identifiers, incremental ingestion, deduplication, and explicit versioning; prevent a stale or conflicting source from silently replacing a trusted record.
4. Evaluate retrieval with representative queries, expected evidence, negative cases, attribution, relevance, freshness, and isolation checks before enabling memory in an agent workflow.
5. Apply least-privilege data access, encryption, retention, deletion, and re-index procedures across source data, graph stores, vector stores, caches, and logs.
6. Report source coverage, ingestion result, retrieval quality evidence, isolation and deletion controls, known gaps, and the reversible rollout plan.

Never ingest secrets, credentials, private keys, or data outside the approved tenant and retention boundary; never present generated memory as a source without attribution.
