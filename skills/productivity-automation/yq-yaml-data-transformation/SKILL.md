---
name: yq-yaml-data-transformation
description: Use when inspecting, querying, validating, merging, converting, or safely editing YAML, JSON, XML, CSV, TSV, INI, or properties data with yq in scripts and CI.
---

# yq YAML Data Transformation

1. Identify the input format, schema assumptions, null behavior, anchors, comments, ordering needs, and whether the operation is read-only or in-place.
2. Start with a query and preview; use explicit output formats and stable expressions before writing files or feeding downstream tools.
3. Quote expressions and shell variables safely, separate data from code, and make locale, numeric, timestamp, and merge behavior explicit.
4. Validate transformed output against the consumer's schema and preserve file permissions, line endings, and required metadata where applicable.
5. Make CI transformations deterministic: pin yq versions, fail on parse errors, log selected paths rather than secrets, and test representative fixtures.

Do not use in-place edits on production configuration without a backup, diff review, and a rollback path.
