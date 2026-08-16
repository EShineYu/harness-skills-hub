---
name: openapi-generator-client-development
description: Use when generating, reviewing, debugging, or maintaining OpenAPI Generator clients, servers, configuration, templates, and generated SDK release workflows.
---

# OpenAPI Generator Client Development

Treat generated API code as a reproducible contract:

1. Identify the OpenAPI document, generator version, target language, generator options, templates, generated output policy, and release target.
2. Separate specification changes, generator configuration, custom templates, generated artifacts, and handwritten extension code.
3. Check naming, nullability, enums, date formats, authentication, pagination, error handling, serialization, and language-specific compatibility.
4. Regenerate in a clean state, review the resulting diff, and compile or test a representative generated client or server.
5. Make durable customization in configuration, templates, or extension points rather than hand-editing generated files.

Do not publish a generated SDK when its source specification, generator version, or generation command is not reproducible.
