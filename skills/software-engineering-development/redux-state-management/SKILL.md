---
name: redux-state-management
description: Use when designing, reviewing, or debugging Redux state, Redux Toolkit slices, selectors, middleware, async flows, normalized data, or state-management boundaries in JavaScript and TypeScript applications.
---

# Redux State Management

1. Identify the state owner and distinguish local UI state, server cache, URL state, and shared client state before creating a store field.
2. Model slices around stable domain boundaries; keep state serializable, normalize relational collections, and derive presentation data with selectors.
3. Use Redux Toolkit reducers and action creators so state transitions are explicit, testable, and narrow; avoid dispatching generic "set everything" actions.
4. Trace async behavior through request lifecycle, cancellation, error state, loading semantics, optimistic updates, and stale-response protection.
5. Review middleware, persistence, DevTools exposure, and selector memoization for correctness, privacy, and rendering cost.
6. Test important reducers, selectors, and user flows with representative transitions, including reset, failure, and concurrent-update cases.

Do not move server data into Redux merely to make it globally reachable when a dedicated server-state cache is the better owner.
