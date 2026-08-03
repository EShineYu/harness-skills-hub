---
name: rails-app-maintenance
description: Use when building, reviewing, or debugging Ruby on Rails applications, routes, controllers, Active Record, migrations, jobs, caching, authorization, tests, or deployment behavior.
---

# Rails App Maintenance

Use this workflow for Rails application changes:

1. Identify the Rails version, route entry point, controller or job path, model callbacks, database changes, and deployment context.
2. Trace parameters, authorization, Active Record queries, transactions, background jobs, caching, and rendered or serialized output.
3. Check N+1 queries, validation and callback side effects, migration lock or backfill risk, job idempotency, secret handling, and test isolation.
4. Preserve the application's existing Rails conventions and make the smallest complete change.
5. Verify with focused model/request/job tests and the real migration or boot path when available; state any production-only risk.
