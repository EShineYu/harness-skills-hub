---
name: kotlin-application-development
description: Use when designing, implementing, reviewing, or debugging Kotlin applications and services, including null-safety, coroutines, data models, Gradle builds, Java interop, and tests.
---

# Kotlin Application Development

Use a contract- and type-driven workflow for Kotlin code:

1. Map modules, Gradle conventions, public APIs, nullability boundaries, Java interop, and supported Kotlin/JVM or multiplatform targets.
2. Keep domain invariants in types and constructors; review sealed hierarchies, data classes, generics, variance, and serialization contracts.
3. For coroutines, check scope ownership, dispatcher choice, cancellation, structured concurrency, blocking calls, and exception propagation.
4. Review resource lifecycles, thread safety, collection behavior, extension functions, and compiler warnings before broad refactors.
5. Verify with the narrowest Gradle compile, unit, integration, static-analysis, and formatting checks available for the project.
6. Report API/ABI compatibility, runtime assumptions, generated-code effects, target gaps, and remaining test risk.

Prefer explicit scopes and types over global state, unchecked casts, or coroutine launches without an owner.
