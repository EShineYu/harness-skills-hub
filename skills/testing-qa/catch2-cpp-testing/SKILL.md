---
name: catch2-cpp-testing
description: Use when designing, reviewing, debugging, or migrating Catch2 C++ unit, integration, property-based, benchmark, and BDD tests.
---

# Catch2 C++ Testing

1. Define the behavior, fixture lifetime, ownership, error model, and supported C++ standard before choosing sections, generators, matchers, or reporters.
2. Keep tests deterministic: control clocks, randomness, filesystem state, threads, environment variables, and external services at the test boundary.
3. Organize scenarios with sections and tags, prefer focused assertions, and make parameterized or property-based cases expose the invariant being checked.
4. Reproduce failures with the same compiler, standard library, build flags, sanitizer settings, seed, and test filters; preserve the smallest failing case.
5. Run the appropriate unit, integration, sanitizer, benchmark, and report jobs in CI, then document flaky-test ownership and safe test-data cleanup.

Do not hide production behavior behind test-only conditionals, rely on assertion order for correctness, or accept timing-sensitive tests without an explicit synchronization contract.
