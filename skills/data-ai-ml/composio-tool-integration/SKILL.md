---
name: composio-tool-integration
description: Use when integrating Composio toolkits and authenticated actions into reliable, least-privilege AI agent workflows.
---

# Composio Tool Integration

1. Choose the smallest toolkit and action that satisfies the user workflow; document the data boundary, actor, side effects, and required scopes.
2. Inspect action schemas, authentication state, provider versions, rate limits, and failure semantics before exposing a tool to an agent.
3. Validate and normalize inputs, make writes idempotent where possible, and require confirmation for destructive or externally visible actions.
4. Test success, malformed input, expired auth, denied scope, timeout, rate-limit, duplicate, and provider-error paths with safe fixtures.
5. Log tool identity, request correlation, outcome, and redacted error context; rotate or revoke credentials and review sandbox/network permissions after use.

Do not grant a broad toolkit or reuse production credentials just because an action is available through Composio.
