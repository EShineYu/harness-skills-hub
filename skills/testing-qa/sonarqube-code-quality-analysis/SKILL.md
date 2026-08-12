---
name: sonarqube-code-quality-analysis
description: Use when configuring, reviewing, debugging, or triaging SonarQube code-quality analysis, including scanners, project bindings, quality profiles, quality gates, issues, coverage, pull-request analysis, and CI integration.
---

# SonarQube Code Quality Analysis

Use this workflow for SonarQube analysis:

1. Identify the SonarQube edition and version, project key, branch or pull-request context, scanner version, language plugins, source and test paths, and CI entry point.
2. Inspect scanner properties, exclusions, generated-code handling, coverage report paths, SCM metadata, token scope, and baseline or new-code definition before changing analysis behavior.
3. Distinguish analyzer findings, quality-profile rules, quality-gate conditions, coverage metrics, and false-positive decisions; preserve issue evidence and affected code context.
4. Run the narrowest affected analysis first and verify the resulting dashboard, pull-request decoration, or CI gate against the intended commit and branch.
5. Report project identifiers, scanner command, analyzed scope, quality-gate result, exclusions, unresolved findings, and any coverage or branch path not verified.

Do not suppress findings, change shared quality profiles or gates, expose scanner tokens, or alter production CI policy without explicit authorization.
