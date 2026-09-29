---
name: pino-nodejs-logging
description: Use when configuring, reviewing, or troubleshooting Pino structured logging in Node.js services, workers, HTTP handlers, tests, and production observability pipelines.
---

# Pino Node.js Logging

1. Identify runtime entry points, log transport, deployment collector, environment-specific levels, request correlation fields, and data-retention requirements.
2. Keep log records structured and stable; attach request, trace, user-safe business, and error context without serializing secrets, credentials, tokens, or unnecessary payloads.
3. Configure serializers, redaction paths, error handling, child loggers, and transports deliberately; preserve error causes and avoid duplicate logging across layers.
4. Check asynchronous logging, process shutdown, worker behavior, stream backpressure, and test capture so observability cannot break the primary request path.
5. Verify a representative success, handled error, unhandled error, and shutdown path, then report redaction coverage, correlation assumptions, and collector-dependent behavior not exercised.
