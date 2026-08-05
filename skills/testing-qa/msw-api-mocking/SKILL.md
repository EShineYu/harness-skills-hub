---
name: msw-api-mocking
description: Use when designing, reviewing, or debugging Mock Service Worker handlers for browser or Node tests, including REST, GraphQL, errors, and per-test overrides.
---

# MSW API Mocking

Use this workflow for Mock Service Worker changes:

1. Identify the API contract, runtime boundary, protocol, request matching rules, and the tests that consume each handler.
2. Keep default handlers representative and override them per test for success, validation, authorization, latency, and server-error paths.
3. Make handler lifecycle explicit across browser and Node setups; prevent real network leakage and shared mutable response state.
4. Match request method, URL, headers, body, and GraphQL operation deliberately, and keep mock behavior aligned with the current contract.
5. Run focused tests in every supported runtime and report unverified browser, worker, or integration behavior.
