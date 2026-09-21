---
name: jq-json-data-transformation
description: Use when inspecting, filtering, validating, or transforming JSON with jq in local automation, API investigation, CI, configuration review, or reproducible data pipelines.
---

# jq JSON Data Transformation

1. Define the input shape, encoding, cardinality, null and error behavior, output contract, and whether the operation is streaming, one document, or a slurped collection.
2. Start with a read-only filter and explicit type guards; handle absent values, arrays, objects, and scalar values deliberately instead of relying on implicit coercion.
3. Pass external data through `--arg`, `--argjson`, or files, select raw or JSON output intentionally, and use exit-status behavior deliberately in scripts and CI.
4. Keep filters deterministic and reviewable; preserve identifiers and ordering only where required, and avoid brittle positional assumptions about API responses.
5. Test against representative valid, empty, partial, malformed, and secret-redacted fixtures before using the filter in an automated mutation or deployment path.

Do not interpolate untrusted data into jq programs, silently convert missing values into valid output, or print credentials and personal data while debugging.
