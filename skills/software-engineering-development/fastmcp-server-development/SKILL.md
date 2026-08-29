---
name: fastmcp-server-development
description: Use when designing, implementing, testing, or reviewing Python MCP servers with FastMCP.
---

# FastMCP Server Development

1. Define the client workflow and choose the smallest appropriate MCP surface: tools for actions, resources for data, and prompts for reusable interaction templates.
2. Give every tool typed, documented inputs and explicit result and error semantics; keep side effects, idempotency, timeouts, and cancellation behavior visible to callers.
3. Separate transport and deployment concerns from domain logic, and validate authentication and authorization at the boundary without logging credentials or tokens.
4. Exercise the server through a real MCP client or inspector, covering valid requests, invalid schemas, unavailable dependencies, permission failures, and concurrent calls.
5. Version breaking tool-contract changes, document required environment variables without secret values, and keep a rollback path for deployments.

Do not expose internal administration or destructive operations as broad tools without least-privilege authorization and a narrowly validated input schema.
