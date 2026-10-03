---
name: mcp-server-integration
description: Use when selecting, configuring, securing, testing, or operating Model Context Protocol servers from an MCP client.
---

# MCP Server Integration

Integrate MCP servers as a controlled client capability:

1. Start from the user workflow and choose the smallest server and capability set; distinguish tools, resources, prompts, and sampling behavior.
2. Verify the server source, version, transport, runtime, permissions, network egress, required environment variables, and whether it is trusted for the data it can access.
3. Configure one client at a time with least-privilege credentials, explicit working directories, bounded timeouts, and safe handling of local or remote transports.
4. Inspect tool schemas and error behavior before use; validate inputs, avoid broad destructive tools, and require confirmation for irreversible actions.
5. Test initialization, capability discovery, normal calls, malformed inputs, unavailable dependencies, auth failures, cancellation, and reconnect behavior with an MCP-compatible client or inspector.
6. Pin versions where practical, record the server configuration without secrets, and define upgrade, rollback, logging, and incident-response steps.

Do not install an MCP server solely because it is popular; review its code, permissions, network access, and data-handling boundary first.
