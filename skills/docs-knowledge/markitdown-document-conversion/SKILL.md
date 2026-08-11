---
name: markitdown-document-conversion
description: Use when converting documents or office files to Markdown with MarkItDown for agent-readable analysis, including conversion scope, output quality, attachments, provenance, sensitive data, and reproducibility.
---

# MarkItDown Document Conversion

Use this workflow for document-to-Markdown conversion:

1. Identify the input format, source ownership, expected language, desired output location, attachment policy, and whether the conversion includes sensitive or regulated content.
2. Check the installed MarkItDown version and its supported invocation before conversion; preserve the original binary as the source of record.
3. Convert a representative file first and inspect headings, tables, links, code, images, page structure, character encoding, and omissions before batch use.
4. Keep conversion inputs, options, outputs, and errors traceable; separate extracted content from interpretation or summaries produced later.
5. Report conversion coverage, known fidelity loss, unsupported elements, and files that need manual review.

Do not upload or fetch documents from unapproved locations, and do not treat converted Markdown as an authoritative replacement for the original file.
