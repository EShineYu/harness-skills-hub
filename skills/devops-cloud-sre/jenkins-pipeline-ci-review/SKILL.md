---
name: jenkins-pipeline-ci-review
description: Use when reviewing, debugging, or hardening Jenkins Pipelines, Jenkinsfiles, agents, shared libraries, credentials, stages, post actions, or CI reliability issues.
---

# Jenkins Pipeline CI Review

Use this workflow for Jenkins Pipeline work:

1. Identify the Jenkins version, controller/agent model, plugins, shared libraries, credentials bindings, triggers, and branch/PR context.
2. Trace each stage, environment variable, workspace path, artifact, cache, and post action before changing pipeline behavior.
3. Check credentials masking, script approvals, shell quoting, secret exposure, agent labels, timeouts, retries, and parallel-stage failure handling.
4. Prefer small Jenkinsfile or shared-library changes over broad plugin, controller, or agent rewrites.
5. Verify syntax with the available linter or a replay/test job, then confirm the changed stage with real CI logs.
6. Report plugin/version assumptions, skipped validation, and any remaining flakiness or infrastructure dependency.

Do not declare a CI issue fixed without evidence from an actual Jenkins run or a clearly stated blocker.
