---
name: grpc-api-service-design
description: Use when designing, reviewing, or debugging gRPC and Protocol Buffers services, including compatibility, deadlines, retries, streaming, metadata, and status handling.
---

# gRPC API Service Design

Use this workflow for gRPC changes:

1. Identify the protobuf package and versioning rules, RPC semantics, client and server implementations, interceptors, and deployment compatibility.
2. Check field numbering, optionality, defaults, enum evolution, error status mapping, deadlines, cancellation, metadata, and authentication.
3. Review idempotency and retry policy together with load balancing, streaming backpressure, message limits, and partial-failure behavior.
4. Preserve observability across client and server boundaries, including trace context, structured errors, metrics, and safe logging.
5. Run contract, serialization, focused unit, and interop tests, then report any language, proxy, or production-network behavior not exercised.
