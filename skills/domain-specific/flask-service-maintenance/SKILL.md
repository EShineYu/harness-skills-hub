---
name: flask-service-maintenance
description: Use when building, reviewing, or debugging Flask applications, application factories, routes, request context, extensions, WSGI deployment, configuration, errors, or tests.
---

# Flask Service Maintenance

Use this workflow for Flask service changes:

1. Identify the application factory or module entry point, blueprints, configuration source, extensions, and WSGI command.
2. Trace the request from route matching through decorators, context-local data, validation, persistence, and response or error handling.
3. Check authentication, CSRF, input validation, secret handling, transaction boundaries, test isolation, and production configuration.
4. Preserve the project's existing Flask patterns and make the smallest behaviorally complete change.
5. Verify with focused route tests and the real startup or WSGI path when available; state any deployment behavior not exercised.
