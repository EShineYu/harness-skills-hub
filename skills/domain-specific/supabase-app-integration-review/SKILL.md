---
name: supabase-app-integration-review
description: Use when reviewing or implementing Supabase-backed apps, including Postgres schema design, Row Level Security, auth, storage, edge functions, realtime, and migrations.
---

# Supabase App Integration Review

Use this workflow for Supabase application work:

1. Identify the app surface, Supabase services in use, schema ownership, migrations, auth providers, and environment separation.
2. Review Row Level Security policies before trusting client-side checks.
3. Check tables, constraints, indexes, functions, storage buckets, realtime subscriptions, and edge functions against the actual data access model.
4. Keep service-role keys server-only and separate public anon usage from privileged maintenance paths.
5. Prefer reproducible migrations and local development commands over console-only changes.
6. Verify with targeted SQL, auth-state test cases, and API calls that exercise allowed and denied paths where possible.
7. Report policy gaps, migration drift, secret exposure risks, and production rollout assumptions.

Do not ship a Supabase integration whose security depends only on frontend route guards.
