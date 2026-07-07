---
name: test-driven-development
description: Use when implementing features or bug fixes where behavior can be specified with tests first, especially shared logic, regressions, parsers, state machines, APIs, or refactors.
---

# Test-Driven Development

Use a red-green-refactor loop:

1. State the behavior in one sentence.
2. Add or update the smallest failing test that captures that behavior.
3. Run the focused test and confirm it fails for the expected reason.
4. Implement the minimal production change.
5. Run the focused test until it passes.
6. Run the relevant broader suite when risk justifies it.
7. Refactor only after tests are green.

Prefer tests at the behavioral boundary over tests that only mirror implementation details.
