---
name: milvus-vector-database-operations
description: Use when designing, reviewing, debugging, or operating Milvus collections, vector indexes, hybrid search, ingestion, tenancy, scaling, and access controls.
---

# Milvus Vector Database Operations

1. Establish the retrieval objective, embedding model and version, vector dimensions, distance metric, filter workload, tenancy boundary, freshness target, and recall/latency budget before choosing a schema or index.
2. Design collections, primary keys, scalar fields, partitions, replicas, and dense or sparse vector fields around access patterns; select and tune an index only with representative data and memory constraints.
3. Keep ingestion, upserts, deletions, schema changes, and embedding migrations idempotent and recoverable; preserve a source-of-truth identifier and a compatible vector contract.
4. Enforce authentication, RBAC, TLS, network boundaries, and least-privilege application credentials; do not put sensitive source text or tokens into diagnostics.
5. Validate relevance, filtered-query correctness, p95 latency, index-build impact, durability, and recovery using production-shaped data before increasing traffic or changing the index.

Do not mix incompatible embeddings in one field, equate approximate-nearest-neighbor results with guaranteed recall, or tune indexes from synthetic queries alone.
