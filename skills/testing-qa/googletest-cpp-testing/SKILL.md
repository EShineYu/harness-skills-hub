---
name: googletest-cpp-testing
description: Use when designing, reviewing, or maintaining C++ unit and integration tests with GoogleTest and GoogleMock, including fixtures, parameterization, death tests, and CMake or CTest integration.
---

# GoogleTest C++ Testing

Use this workflow for GoogleTest and GoogleMock work:

1. Identify the C++ standard, compiler and sanitizer matrix, test target, fixture lifecycle, dependency seams, and CMake or CTest entrypoint.
2. Keep tests deterministic and isolated; control clocks, randomness, filesystem, network, threads, and global state rather than relying on order or sleeps.
3. Choose assertions, typed or value-parameterized tests, matchers, fakes, and mocks that make the behavior and failure evidence explicit; verify mock ownership and call expectations.
4. Cover normal, boundary, invalid, exception, resource, concurrency, and cleanup paths, including death tests only where process termination is the contract.
5. Run focused tests, then the relevant CTest and sanitizer configuration; report flakes, leaks, skipped cases, platform assumptions, and untested integration boundaries.

Do not weaken an assertion or add an order dependency just to make a failing test pass.
