---
name: laravel-app-maintenance
description: Use when building, reviewing, or debugging Laravel applications, routes, controllers, middleware, Eloquent models, migrations, queues, validation, or authorization.
---

# Laravel App Maintenance

Use this workflow for Laravel work:

1. Identify the Laravel version, PHP version, packages, environment config, queue/cache/session drivers, database, and test commands.
2. Trace routes, controllers, middleware, form requests, policies, services, jobs, events, listeners, models, migrations, and Blade/API responses.
3. Keep validation, authorization, persistence, side effects, queues, and presentation boundaries clear.
4. Check Eloquent query shape, N+1 risk, mass assignment, transaction scope, migration safety, secret handling, and queue idempotency.
5. Verify through focused feature tests or HTTP requests, then run the relevant PHPUnit/Pest target when shared behavior changed.
6. Report environment assumptions, database side effects, queue behavior, and any unverified external integrations.

Do not hide authorization, validation, or persistence failures behind generic redirects or catch-all responses.
