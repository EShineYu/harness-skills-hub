---
name: pocketbase-backend-development
description: Use when designing, implementing, reviewing, or operating PocketBase collections, API rules, authentication, file storage, migrations, hooks, realtime subscriptions, or deployment workflows.
---

# PocketBase Backend Development

1. Model collections, relations, indexes, validation, ownership, and tenant boundaries before exposing a client-facing collection.
2. Define list, view, create, update, and delete API rules separately; test both permitted and denied requests with ordinary-user credentials.
3. Keep admin credentials, auth configuration, storage settings, and deployment secrets outside application source and browser bundles.
4. Make migrations and hooks explicit, ordered, idempotent where possible, and tested against representative existing records before deployment.
5. Review realtime subscriptions, file access, rate limits, backups, restore drills, and schema rollback together with client behavior.
6. Verify authentication, authorization, validation, upload, and failure paths through the actual API or client application.

Do not consider a collection secure because an admin request succeeds; authorization must be proven with the intended client role.
