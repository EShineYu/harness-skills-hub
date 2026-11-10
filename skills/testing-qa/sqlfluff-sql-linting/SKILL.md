---
name: sqlfluff-sql-linting
description: Use when configuring SQLFluff or diagnosing SQL lint, dialect, and templating failures in SQL files or dbt projects.
---

# SQLFluff SQL linting

- Inspect the installed SQLFluff version, SQL dialect, inherited configuration, templater, and CI command. Select the actual database dialect rather than ANSI merely to remove parse errors.
- Reproduce with lint on a narrow file selection first. Separate parser and templater failures from style violations; inspect rendered SQL when templating hides the cause. dbt projects need the compatible dbt templater and their existing project/profile configuration.
- Treat project macros and templating plugins as executable project code. Use the authorized local environment; do not load production credentials or execute warehouse queries just to lint SQL.
- Propose the smallest rule/configuration change consistent with the repository convention. Avoid broad exclusions or ignored parser errors that hide unvalidated SQL.
- Run fix only within the authorized file scope after inspecting lint output. Keep SQLFluff's default refusal to fix unparsable or templating-error files; do not enable fix-even-unparsable to force progress.
- Review the complete SQL diff for changed joins, predicates, quoting, null handling, and templated branches. Rerun lint and the existing SQL/dbt tests; lint success alone does not prove query equivalence or database acceptance.

Consult installed-version documentation: https://docs.sqlfluff.com/en/stable/gettingstarted.html
