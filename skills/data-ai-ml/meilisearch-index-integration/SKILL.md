---
name: meilisearch-index-integration
description: Use when designing, reviewing, debugging, or operating Meilisearch indexes, ingestion, search settings, filters, ranking, tasks, API keys, and application integration.
---

# Meilisearch Index Integration

Use this workflow for Meilisearch changes:

1. Identify the index primary key, document source, ingestion path, task lifecycle, searchable and displayed attributes, and target environment.
2. Treat filterable, sortable, faceted, ranking, typo-tolerance, synonym, and stop-word settings as an application contract with the search UI.
3. Make asynchronous task completion visible; batch writes safely and check reindex, rollback, and stale-document behavior.
4. Scope API keys and tenant tokens to the least required indexes and actions, and keep private or sensitive fields out of indexed documents.
5. Verify representative queries, filters, pagination, relevance, and permissions against a running target when available.

Do not assume an accepted indexing task means the documents are searchable or correctly configured.
