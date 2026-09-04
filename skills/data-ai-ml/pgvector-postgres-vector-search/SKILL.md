---
name: pgvector-postgres-vector-search
description: Use when designing, reviewing, tuning, or migrating pgvector-backed PostgreSQL vector storage, similarity search, indexes, filters, and retrieval evaluation.
---

# pgvector PostgreSQL Vector Search

Use this workflow for pgvector work:

1. Identify the PostgreSQL and pgvector versions, extension lifecycle, embedding model and version, vector dimension, distance metric, row ownership, tenant boundary, and query workload.
2. Design the relational schema, metadata filters, ingestion idempotency, update/delete behavior, and embedding compatibility before adding vectors or indexes.
3. Select exact search, HNSW, or IVFFlat only against measured corpus size, filter selectivity, latency, recall, memory, build-time, and maintenance constraints.
4. Apply tenant and authorization filters at the database query boundary; test empty input, dimension mismatch, deleted records, and cross-tenant retrieval attempts.
5. Treat embedding-model or dimension changes as explicit backfill and migration work with a rollback path, rather than mixing incompatible vectors in one query path.
6. Report schema assumptions, query plans, quality and latency evidence, migration state, and residual privacy or relevance risks.

Never claim retrieval quality from a few anecdotal queries or relax tenant filters to improve apparent recall.
