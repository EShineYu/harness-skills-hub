---
name: react-component-testing
description: Use when writing, reviewing, or debugging React component tests with Testing Library, including user interactions, async UI, accessibility queries, and test isolation.
---

# React Component Testing

Use this workflow for React component tests:

1. Define the user-visible behavior, state transitions, loading and error paths, and the smallest realistic test boundary.
2. Query by accessible role, label, name, or visible text; use user-level interactions and avoid asserting private component implementation details.
3. Make asynchronous expectations explicit, control timers and network boundaries, and clean up shared state between tests.
4. Mock only external boundaries, keep fixtures representative, and verify keyboard and accessibility behavior where the UI requires it.
5. Run the focused test file and the relevant project test command, then report browser, environment, or integration behavior that remains unverified.
