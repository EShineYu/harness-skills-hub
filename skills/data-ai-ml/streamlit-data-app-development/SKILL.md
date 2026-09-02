---
name: streamlit-data-app-development
description: Use when building, reviewing, or troubleshooting Streamlit data and AI applications, including widgets, session state, caching, multipage navigation, data access, and deployment configuration.
---

# Streamlit Data App Development

1. Map the user journey, rerun boundaries, data sources, permissions, latency budget, and failure states before selecting widgets or layout.
2. Keep per-user interaction data in session state with explicit initialization and reset behavior; do not rely on mutable global state for user-specific data.
3. Cache only deterministic, safely scoped resources or data, and define invalidation for credentials, parameters, freshness, and schema changes.
4. Validate widget inputs, bound expensive queries, redact sensitive values, and keep server credentials outside the client-visible application code.
5. Review multipage navigation, deep links, empty states, errors, accessibility, and concurrent-user effects alongside the happy path.
6. Verify a real browser flow with representative inputs and a fresh session before calling a data app ready to deploy.

Do not cache user-specific or authorization-scoped results in a way that can expose one user's data to another.
