---
name: testify-go-testing
description: Use when writing or reviewing Go tests with testify assertions, suites, mocks, fixtures, and failure diagnostics.
---

# Testify Go Testing

1. Define the behavior, test isolation boundary, and expected failure before choosing assertions or mocks.
2. Use precise assertions with useful failure messages; compare structured values deliberately and avoid over-mocking.
3. Keep suites and fixtures deterministic, independent, and safe for parallel execution where applicable.
4. Verify error paths, context cancellation, concurrency behavior, and cleanup in addition to the happy path.
5. Run focused tests first, then the package or repository regression suite; preserve actionable failure output.

Do not use `require` or mocks to bypass an unverified production contract.
