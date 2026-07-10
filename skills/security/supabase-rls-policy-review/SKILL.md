---
name: supabase-rls-policy-review
description: Use when reviewing Supabase or Postgres Row Level Security policies, auth.uid rules, JWT claims, service-role boundaries, storage policies, realtime access, or multi-tenant data isolation.
---

# Supabase RLS Policy Review

Review data access from the caller identity to the row:

1. Identify tables, storage buckets, roles, JWT claims, tenant keys, and service-role code paths.
2. Confirm RLS is enabled where user-scoped data is exposed.
3. Check `SELECT`, `INSERT`, `UPDATE`, and `DELETE` policies separately.
4. Verify `USING` and `WITH CHECK` expressions match the intended ownership and tenant rules.
5. Test allowed, denied, anonymous, authenticated, and service-role cases with representative rows.
6. Watch for bypasses through RPC, views, triggers, realtime, storage, or server-side clients.
7. Report the exact policy risk, exploit path, and verification query or request.

Do not rely on frontend filters or route guards as proof of database isolation.
