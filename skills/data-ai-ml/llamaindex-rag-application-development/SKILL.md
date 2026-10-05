---
name: llamaindex-rag-application-development
description: Use when designing, implementing, evaluating, or reviewing LlamaIndex data ingestion, retrieval, and RAG applications.
---

# LlamaIndex RAG Application Development

Build LlamaIndex applications with explicit retrieval and evaluation boundaries:

1. Define the user task, source-of-truth data, freshness target, latency budget, and answer/citation contract before choosing an index.
2. Make ingestion, parsing, chunking, metadata, embedding, and persistence decisions explicit; preserve provenance so every answer can be traced to source material.
3. Choose retrievers, postprocessors, routers, and response synthesis deliberately; keep retrieval quality separate from generation quality.
4. Validate filters, tenant boundaries, prompt-injection resistance, secret handling, and authorization before exposing tools or indexed content.
5. Add offline datasets and deterministic retrieval tests, then measure recall, faithfulness, citation correctness, latency, and cost with representative queries.
6. Treat indexes as versioned artifacts: document rebuild, migration, deletion, re-embedding, cache invalidation, and rollback procedures.

Do not treat a plausible answer or a passing demo query as evidence that a RAG pipeline is relevant, grounded, secure, or production-ready.
