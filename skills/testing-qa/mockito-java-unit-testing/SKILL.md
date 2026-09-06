---
name: mockito-java-unit-testing
description: Use when writing, reviewing, or repairing Java unit tests with Mockito, including mocks, spies, stubbing, verification, argument matchers, JUnit integration, and test isolation.
---

# Mockito Java Unit Testing

1. Establish the unit's observable behavior, collaborators, public contract, and whether a real fake or in-memory implementation is clearer than a mock.
2. Construct the system under test explicitly; use Mockito extension or setup consistently and avoid shared mutable mocks across tests.
3. Stub only interactions that drive the tested branch, and make return values, exceptions, time, randomness, and asynchronous completion deterministic.
4. Verify meaningful observable effects and essential collaboration boundaries; avoid asserting every implementation detail or call order unless the order is contractual.
5. Exercise success, failure, null or empty input, retries, and argument-capture paths where relevant, then run the focused test class and the project test command.

Never use lenient stubs, deep stubs, or partial spies merely to make a brittle test pass without documenting why the design boundary requires them.
