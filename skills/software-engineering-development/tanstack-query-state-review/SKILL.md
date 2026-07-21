---
name: tanstack-query-state-review
description: Use when designing, reviewing, or debugging TanStack Query server-state flows, query keys, cache invalidation, mutations, optimistic updates, retries, pagination, hydration, or stale data.
---

# TanStack Query State Review

Use TanStack Query for server state as a cache with explicit lifecycle rules:

1. Identify the server-state boundary, data ownership, fetcher contract, query client setup, and framework adapter in use.
2. Review query keys, enabled conditions, stale time, cache time, retries, cancellation, suspense, hydration, and error handling together.
3. For mutations, trace optimistic updates, rollback, invalidation, refetch, race conditions, and idempotency.
4. Check pagination, infinite queries, dependent queries, prefetching, and background refresh against user-visible loading states.
5. Keep local client state separate from server state unless there is a deliberate synchronization contract.
6. Verify behavior with targeted tests, browser flows, or devtools evidence for cache, invalidation, and stale-data cases.

Do not paper over stale or duplicated data by adding broad refetches before explaining the cache contract.
