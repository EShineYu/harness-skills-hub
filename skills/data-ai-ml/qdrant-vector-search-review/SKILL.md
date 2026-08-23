---
name: qdrant-vector-search-review
description: Use when designing, reviewing, or troubleshooting Qdrant collections, vectors, payload filters, indexes, ingestion, search quality, or RAG retrieval behavior.
---

# Qdrant Vector Search Review

Use this workflow for Qdrant work:

1. Identify the collection schema, vector names and dimensions, distance metric, embedding model and version, payload contract, tenancy boundary, and expected query workload.
2. Verify that ingestion, upserts, deletions, payload filters, and collection migrations preserve identifiers, embedding compatibility, and data isolation.
3. Review index and quantization choices against measured corpus size, filter selectivity, latency targets, memory limits, and recall requirements.
4. Test retrieval with representative queries, empty or malformed input, filter edge cases, and known relevant and irrelevant examples.
5. Separate retrieval quality, operational latency, storage cost, and embedding-model changes; measure each claimed improvement with a reproducible evaluation.
6. Report schema assumptions, migration or backfill needs, quality evidence, and remaining relevance or privacy risks.

Do not change a distance metric, embedding dimension, or tenant filter without an explicit migration and isolation plan.
