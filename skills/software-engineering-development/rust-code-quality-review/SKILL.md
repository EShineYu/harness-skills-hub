---
name: rust-code-quality-review
description: Use when reviewing or repairing Rust code quality, ownership and lifetime issues, cargo workspace layout, clippy findings, formatting, unsafe blocks, and release checks.
---

# Rust Code Quality Review

Use this workflow for Rust code-quality work:

1. Identify the crate graph, workspace layout, edition, MSRV policy, feature flags, and target platforms.
2. Separate compiler errors, Clippy lints, formatting drift, dependency issues, unsafe code, and behavior-changing refactors.
3. Prefer small ownership, borrowing, and lifetime fixes over broad rewrites that hide the original intent.
4. Review error handling, `Result` propagation, panics, unwraps, async runtime boundaries, and trait-object choices.
5. Treat `unsafe` blocks as design claims: require invariants, narrow scope, and tests or upstream guarantees.
6. Verify with the narrowest `cargo check`, `cargo test`, `cargo clippy`, and `cargo fmt --check` commands available.
7. Report remaining lint suppressions, MSRV risks, feature compatibility gaps, and untested target platforms.

Do not introduce new macros, global state, or unsafe abstractions unless the current codebase already justifies them.
