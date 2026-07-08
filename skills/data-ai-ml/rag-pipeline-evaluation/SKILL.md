---
name: rag-pipeline-evaluation
description: Use when designing, reviewing, debugging, or evaluating retrieval-augmented generation pipelines, LangChain-style chains, vector retrieval, embeddings, chunking, prompts, citations, or LLM answer quality.
---

# RAG Pipeline Evaluation

Evaluate retrieval and generation as separate failure surfaces:

1. Define the user question set, expected answer shape, and required citation behavior.
2. Inspect ingestion, chunking, metadata, embedding model, index, retriever filters, and reranking.
3. Test retrieval recall before judging answer quality.
4. Check prompt assembly, context ordering, truncation, tool calls, and model parameters.
5. Use fixed evaluation cases with source documents and compare retrieved evidence to final answers.
6. Track hallucinations, missing citations, stale context, privacy leaks, and latency/cost tradeoffs.
7. Recommend targeted fixes to the retrieval stage, generation stage, or evaluation harness.

Do not tune prompts to hide retrieval failure. Prove the evidence path first.
