---
name: great-expectations-data-quality
description: Use when designing, reviewing, debugging, or operating Great Expectations data-quality checks, expectation suites, validation definitions, checkpoints, Data Docs, and pipeline integration.
---

# Great Expectations Data Quality

Use this workflow for Great Expectations work:

1. Identify the Great Expectations version, data sources, datasource configuration, asset boundaries, batch definitions, runtime environment, and ownership of each quality rule.
2. Translate business contracts into explicit expectations for schema, nullability, uniqueness, ranges, distributions, referential integrity, freshness, and accepted exceptions.
3. Separate rule definition, data access configuration, validation execution, checkpoint orchestration, result storage, alerting, and published Data Docs.
4. Avoid brittle checks: define tolerances and thresholds intentionally, preserve representative test data, and distinguish warning-level drift from release-blocking violations.
5. Validate an expectation suite against known-good and deliberately invalid batches before relying on it in a pipeline or deployment gate.
6. Report missing ownership, undocumented exceptions, unbounded scans, sensitive values in validation output, and unverified alert routing separately.

Do not relax data-quality thresholds or suppress failing validations without documenting the data-contract and downstream impact.
