---
name: supabase-rls-security-review
description: Use when reviewing Supabase Row Level Security policies, auth boundaries, Postgres grants, storage access, edge functions, or client data exposure.
---

# Supabase RLS Security Review

Review Supabase changes from identity to database enforcement:

1. Identify the tables, storage buckets, auth roles, JWT claims, policies, grants, functions, and client queries affected.
2. Confirm RLS is enabled where required and that policies separately cover select, insert, update, delete, and service-role paths.
3. Check whether policies depend on trustworthy claims, tenant keys, ownership columns, soft-delete flags, or helper functions.
4. Look for bypasses through exposed views, RPC functions, storage rules, permissive grants, anon keys, or server-side service-role leakage.
5. Validate with role-specific SQL tests or API calls for allowed and denied cases when the project has a Supabase test setup.
6. Report the exact actor, object, operation, and expected allow/deny outcome for each finding.

Do not rely on frontend checks as evidence that Supabase data access is restricted.
