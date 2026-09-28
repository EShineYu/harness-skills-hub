---
name: elixir-functional-service-development
description: Use when designing, implementing, reviewing, or debugging Elixir applications and OTP services, including processes, supervision, GenServer, Mix, and BEAM concurrency.
---

# Elixir Functional Service Development

Review Elixir systems as explicit OTP contracts:

1. Map applications, supervision trees, processes, message protocols, registries, dependencies, and supported OTP/Elixir versions.
2. Keep state transitions and failure semantics explicit; review GenServer callbacks, mailbox behavior, timeouts, links, monitors, and task ownership.
3. Check pattern matching, guards, immutable data flow, protocol boundaries, serialization, and resource cleanup at external-system edges.
4. Review Mix configuration, releases, telemetry, logging, configuration secrets, and hot-upgrade or deployment assumptions.
5. Verify with focused ExUnit tests, property tests, Dialyzer or type checks, formatting, and failure/restart scenarios.
6. Report supervision gaps, backpressure risks, compatibility assumptions, and untested distributed behavior.

Prefer small supervised processes and explicit message contracts over shared mutable state or unowned tasks.
