---
name: spring-boot-service-maintenance
description: Use when designing, reviewing, or debugging Spring Boot services, configuration, controllers, beans, data access, transactions, tests, or production behavior.
---

# Spring Boot Service Maintenance

Use this workflow for Spring Boot work:

1. Identify the Spring Boot version, Java/Kotlin version, starters, profiles, config sources, runtime environment, and test commands.
2. Trace controllers, services, repositories, beans, configuration properties, filters, interceptors, transactions, and async work before changing behavior.
3. Keep transport, validation, authorization, business logic, persistence, and observability boundaries explicit.
4. Check bean lifecycle, conditional configuration, profile drift, transaction boundaries, connection pools, migrations, and error mapping.
5. Verify with focused slice or integration tests first, then run the affected build target when shared configuration changes.
6. Report runtime profile assumptions, untested integrations, data migration risk, and changed operational behavior.

Do not paper over configuration or dependency-injection failures with broad catch-all fallbacks.
