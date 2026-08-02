---
name: elasticsearch-query-index-review
description: Use when reviewing Elasticsearch mappings, analyzers, queries, aggregations, index lifecycle, ingestion, relevance, or search performance issues.
---

# Elasticsearch Query Index Review

Use this workflow for Elasticsearch work:

1. Identify the Elasticsearch version, cluster topology, index templates, mappings, analyzers, ingest pipelines, ILM policy, and query entry points.
2. Separate indexing, mapping, analyzer, query DSL, aggregation, pagination, and operational concerns before changing behavior.
3. Check shard sizing, refresh behavior, dynamic mappings, field types, keyword/text choices, nested data, scripts, and expensive queries.
4. Validate relevance changes with representative queries and performance changes with profile/explain or search metrics when available.
5. Prefer explicit mapping/query changes over broad reindexing or cluster-level tuning.
6. Report reindex requirements, backward compatibility, cluster risk, and any untested production data assumptions.

Do not promise relevance or latency improvements without query evidence or clearly labeled assumptions.
