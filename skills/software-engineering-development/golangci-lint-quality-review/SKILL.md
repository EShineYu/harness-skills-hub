---
name: golangci-lint-quality-review
description: Use when configuring, reviewing, or repairing golangci-lint rules, exclusions, generated-code handling, CI checks, or Go lint findings.
---

# GolangCI-Lint Quality Review

Use this workflow for golangci-lint work:

1. Identify the Go version, golangci-lint version, configuration format, module layout, generated code, build tags, and CI entry points.
2. Compare enabled, disabled, fast, and default linters with the project's supported Go version and existing `go vet`, test, and formatting checks.
3. Keep linter settings, per-path exclusions, issue limits, and generated-file policy explicit and narrowly scoped.
4. Classify findings as correctness, security, concurrency, API, maintainability, or style before choosing a fix or suppression.
5. Prefer local code fixes; add suppressions only with a documented, reachable false-positive reason and the narrowest practical scope.
6. Run the repository's configured lint command and focused Go tests, then report changed rules, remaining findings, skipped packages, and version assumptions.

Do not mass-autofix, broadly disable linters, or change the supported Go version without an explicit migration decision.
