---
name: pydantic-model-validation
description: Use when designing, reviewing, or debugging Pydantic models, TypeAdapter boundaries, settings, validation, serialization, or JSON Schema contracts in Python applications.
---

# Pydantic Model Validation

Use this workflow for Pydantic changes:

1. Identify the Pydantic major version and the boundary being modeled: request, configuration, persistence, message, or response.
2. Trace defaults, nullability, extra-field behavior, coercion, aliases, field and model validators, serializers, and error handling.
3. Keep validation deterministic and side-effect free; put cross-field invariants at the model boundary and domain behavior in the domain layer.
4. Check serialization, JSON Schema, sensitive fields, strictness, and compatibility with downstream clients or stored data.
5. Run focused valid, invalid, round-trip, and schema tests, then report any unverified version or integration risk.
