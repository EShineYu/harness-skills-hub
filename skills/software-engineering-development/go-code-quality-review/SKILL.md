---
name: go-code-quality-review
description: Use when reviewing or repairing Go code quality, module layout, gofmt/go vet/staticcheck findings, race tests, benchmarks, and safe refactors.
---

# Go Code Quality Review

Use this workflow for Go code-quality work:

1. Identify the module layout, supported Go version, build tags, generated code, and existing lint or CI commands.
2. Separate formatting, vet/static analysis, API compatibility, concurrency safety, test flakiness, and benchmark concerns.
3. Prefer idiomatic standard-library patterns and small package-local fixes before introducing helpers or dependencies.
4. Check error handling, context cancellation, goroutine lifetimes, data races, table-driven tests, and public API contracts.
5. Keep `go.mod`, `go.sum`, generated files, and vendored code changes scoped to the requested fix.
6. Verify with the narrowest relevant `go test`, `go test -race`, `go vet`, lint, or benchmark command.
7. Report remaining unsafe concurrency assumptions, skipped packages, and compatibility risks.

Do not rewrite package structure or public APIs unless the migration path and affected callers are explicit.
