---
name: hurl-http-integration-testing
description: Use when writing, reviewing, or debugging Hurl files for deterministic HTTP integration, contract, and end-to-end tests.
---

# Hurl HTTP Integration Testing

1. Define the service contract, test fixture lifecycle, authentication boundary, and environment-specific variables before writing a `.hurl` file.
2. Keep requests explicit and assertions meaningful: status, headers, cookies, JSON paths, schemas, and important negative cases.
3. Make tests deterministic with isolated data, stable clocks or IDs, bounded retries, and cleanup; never hard-code credentials or persist sensitive responses.
4. Run suites against a disposable or controlled environment, capture concise diagnostics, and distinguish transport failures from contract failures.
5. Integrate Hurl into CI with fail-fast ownership, artifact redaction, and a documented reproduction command for each failure.

Do not rely on a 2xx response alone as proof that an HTTP workflow is correct.
