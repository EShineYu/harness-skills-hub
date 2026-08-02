---
name: jest-unit-test-maintenance
description: Use when writing, debugging, or modernizing Jest unit and integration tests, including mocks, fake timers, snapshots, ESM/CommonJS configuration, coverage, watch mode, or flaky test isolation.
---

# Jest Unit Test Maintenance

Use this workflow for Jest work:

1. Identify the Jest version, runner, transform stack, module system, test environment, setup files, and affected test command.
2. Reproduce the smallest failing test before changing production code or broad test configuration.
3. Separate assertion failures, mock state leaks, timer behavior, snapshot drift, transform issues, and environment mismatches.
4. Prefer behavior-focused assertions over brittle implementation details, excessive snapshots, or shared mutable fixtures.
5. Keep mocks scoped, reset state deliberately, and avoid hiding real integration boundaries with global stubs.
6. Validate the changed test file first, then the affected suite or coverage command when behavior changed.
7. Report whether failures were product defects, test defects, config defects, or intentional expectation updates.

Do not update snapshots blindly without explaining the behavior change they encode.
