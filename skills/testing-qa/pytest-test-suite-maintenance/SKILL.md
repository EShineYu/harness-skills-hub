---
name: pytest-test-suite-maintenance
description: Use when adding, repairing, or reviewing Python pytest suites, fixtures, parametrization, async tests, flaky tests, coverage, plugins, or fast targeted regression tests.
---

# Pytest Test Suite Maintenance

Use this workflow for pytest work:

1. Identify the behavior under test, public interface, existing fixture layout, markers, plugins, and test command.
2. Prefer assertions against observable behavior and stable contracts instead of internal implementation details.
3. Keep fixtures explicit, scoped, deterministic, and cheap; avoid hidden global state or order-dependent cleanup.
4. Use parametrization for meaningful cases, not for hiding unrelated scenarios in one large test.
5. For flaky or async tests, check timeouts, event loops, randomness, IO, shared resources, and fixture teardown.
6. Run the narrowest failing or added test first, then expand to the related module or coverage target when risk warrants it.
7. Report the covered behavior, failing case fixed, command used, and any untested edge cases.

Do not make tests pass by weakening assertions or skipping failures without a tracked reason.
