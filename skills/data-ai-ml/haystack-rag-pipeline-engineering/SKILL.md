---
name: haystack-rag-pipeline-engineering
description: Use when building, reviewing, or evaluating Haystack pipelines for retrieval-augmented generation, search, or AI agents.
---

# Haystack RAG Pipeline Engineering

1. Define the user task, corpus ownership, freshness requirement, privacy boundary, expected answer behavior, and measurable success criteria before selecting components.
2. Build explicit component pipelines for ingestion, conversion, splitting, embedding, retrieval, generation, and evaluation; record each interface and failure mode.
3. Keep credentials, model settings, and infrastructure endpoints outside source files. Apply metadata filters and access controls before retrieval rather than after content reaches a prompt.
4. Evaluate on versioned representative queries with relevance, groundedness, citation, latency, and failure-case measures; inspect retrieved documents separately from final answers.
5. Trace pipeline inputs, routing, fallbacks, and outputs without storing sensitive source text unnecessarily, then test retrieval degradation and unavailable-model paths.

Do not claim a RAG pipeline is correct solely because it returns fluent answers.
