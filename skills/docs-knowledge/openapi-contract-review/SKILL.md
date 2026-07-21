---
name: openapi-contract-review
description: Use when designing, reviewing, or debugging OpenAPI specifications, generated clients, request and response schemas, versioning, compatibility, validation, or API documentation.
---

# OpenAPI Contract Review

Review API contracts as executable compatibility surfaces:

1. Identify the affected endpoints, consumers, producers, versioning policy, and generated artifacts.
2. Check paths, methods, parameters, request bodies, responses, status codes, headers, security schemes, and examples.
3. Validate schema composition, required fields, nullability, enums, formats, discriminators, and backward compatibility.
4. Compare the OpenAPI contract with real controller behavior, tests, mocks, SDKs, and documentation.
5. Run available validators, schema diff tools, generated-client checks, or representative HTTP requests.
6. Report breaking changes, ambiguous fields, missing examples, and any runtime behavior not proven by the spec.

Do not treat a valid YAML file as a valid API contract. Tie the spec to real clients and server behavior.
