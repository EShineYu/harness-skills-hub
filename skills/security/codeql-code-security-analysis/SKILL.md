---
name: codeql-code-security-analysis
description: Use when designing, reviewing, running, or troubleshooting CodeQL code-scanning databases, queries, packs, SARIF results, and CI workflows.
---

# CodeQL Code Security Analysis

Use this workflow for CodeQL work:

1. Identify supported languages, repository revision, build mode, dependency resolution, query suite or custom pack, and the CI identity before changing analysis.
2. Keep database creation reproducible; record source checkout, build commands, extractor versions, query packs, and any generated artifacts used for a result.
3. Review sources, sinks, sanitizers, data flow, precision, and threat model; distinguish a true vulnerability from a modeling gap or an intentional suppression.
4. Run focused queries first, then the configured suite, inspect SARIF locations and paths, and verify that fixes or suppressions do not hide neighboring variants.
5. Protect source, SARIF, and query-pack contents; report alert counts, severities, changed paths, baseline comparison, and unverified build or language coverage.

Do not upload private source, query results, or credentials to an external service without explicit authorization.
