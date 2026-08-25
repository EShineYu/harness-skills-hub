---
name: bruno-api-collection-testing
description: Use when creating, reviewing, or running Bruno API collections, environments, authentication variables, request assertions, scripts, and collection-based regression checks.
---

# Bruno API Collection Testing

Use this workflow for Bruno collection work:

1. Identify the target environment, base URL, authentication method, API contract, and whether requests mutate data before running a collection.
2. Keep credentials and mutable environment values in local or secret-backed variables; never commit tokens, passwords, or production secrets into collection files.
3. Give each request a stable business name and cover expected success, validation failure, authorization failure, and relevant boundary responses.
4. Keep pre-request and post-response scripts small, deterministic, and explicit about their inputs and assertions.
5. Prefer non-production environments for write requests. Run against production only with explicit scope and a reversible test-data plan.
6. Verify status, headers, schema-critical fields, and side effects; distinguish a transport success from a correct business response.

Do not weaken assertions or silently skip a failing request merely to make a collection pass.
