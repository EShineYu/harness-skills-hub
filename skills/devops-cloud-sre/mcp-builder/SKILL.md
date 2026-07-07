---
name: mcp-builder
description: Use when designing, building, reviewing, or documenting Model Context Protocol servers, tools, resources, authentication, transport, and client integration.
---

# MCP Builder

Build MCP integrations deliberately:

1. Define the user workflow the MCP server should unlock.
2. Decide which capabilities are tools, resources, prompts, or external documentation.
3. Specify input schemas, output shapes, errors, and auth requirements.
4. Keep tool calls deterministic and safe around credentials or destructive operations.
5. Add local smoke tests or request/response examples.
6. Document client setup and environment variables without exposing secrets.
7. Verify with an MCP-compatible client when possible.

Prefer a small reliable server over a broad wrapper with unclear semantics.
