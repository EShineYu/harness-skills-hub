---
name: dbt-data-transformation-review
description: Use when designing, reviewing, testing, or debugging dbt projects, models, sources, tests, macros, lineage, incremental strategies, contracts, or warehouse transformations.
---

# dbt Data Transformation Review

Use this workflow for reliable dbt project changes:

1. Identify the dbt Core or Fusion version, adapter, warehouse, target, project conventions, and affected model lineage before editing.
2. Keep source assumptions explicit and separate staging, intermediate, and business-facing transformations according to the project structure.
3. Review joins, grain, null handling, deduplication, time boundaries, incremental predicates, schema changes, and materialization costs.
4. Add focused data tests and model contracts for business invariants; do not substitute successful SQL compilation for data correctness.
5. Use state selection or the smallest affected DAG for iteration, then run the required upstream and downstream checks against a safe target.
6. Report commands, selected nodes, target environment, row-level validation, test results, generated artifacts, and unverified production assumptions.

Do not run destructive full refreshes or production-targeted transformations without explicit scope and impact confirmation.
