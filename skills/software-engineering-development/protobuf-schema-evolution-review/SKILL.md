---
name: protobuf-schema-evolution-review
description: Use when designing, reviewing, or migrating Protocol Buffers schemas, generated clients, RPC messages, field compatibility, or rollout contracts.
---

# Protobuf Schema Evolution Review

Review `.proto` changes as wire-compatibility contracts:

1. Inventory packages, syntax, field numbers, reserved names/numbers, enums, oneofs, options, and generated-code versions.
2. Check additive changes, wire types, scalar defaults, unknown-field handling, enum evolution, and safe deprecation/removal.
3. Map every producer, consumer, RPC boundary, persistence format, and rollout order affected by the schema.
4. Review JSON mapping, naming, presence semantics, validation, and language-specific generated API behavior.
5. Keep compatibility checks and lint/breaking-change checks deterministic in CI; do not rely on one generated client.
6. Test old/new encoders and decoders, mixed-version RPCs, unknown fields, and rollback or downgrade paths.

Do not reuse a field number or infer compatibility from a successful source-code compilation alone.
