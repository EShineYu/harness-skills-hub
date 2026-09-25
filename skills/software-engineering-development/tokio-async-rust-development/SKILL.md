---
name: tokio-async-rust-development
description: Use when designing, implementing, reviewing, or debugging Rust async systems built on Tokio, including tasks, cancellation, channels, I/O, timeouts, backpressure, and async tests.
---

# Tokio Async Rust Development

Use a lifecycle- and ownership-first workflow for Tokio code:

1. Map the runtime configuration, task ownership, join handles, cancellation paths, and shutdown contract.
2. Check blocking work, I/O readiness, timeout boundaries, channel capacity, backpressure, and shared-state synchronization.
3. Propagate errors explicitly and preserve context across spawned tasks; do not hide panics or detached task failures.
4. Review `select!` branches, cancellation safety, retry loops, fairness, and resource cleanup under partial failure.
5. Verify with focused `cargo check`, `cargo test`, `cargo clippy`, and async integration tests; use loom or stress tests where races matter.
6. Report behavior changes, runtime assumptions, untested platforms, and remaining concurrency risks.

Prefer structured task ownership and explicit shutdown over detached background work.
