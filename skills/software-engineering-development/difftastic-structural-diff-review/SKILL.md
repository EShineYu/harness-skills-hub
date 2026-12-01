---
name: difftastic-structural-diff-review
description: Use when reviewing code changes with Difftastic to distinguish syntax changes from formatting noise, compare files or directories, or inspect conflict sides. Pair structural output with a normal text diff; this is not a merge or correctness checker.
---

# Difftastic Structural Diff Review

Identify the exact before/after files or revisions and check `difft --version`. Preserve original files and capture a normal text diff alongside structural output.

- Compare explicit files with `difft before.js after.js`. For repository integration, consult the official Git guide and use a per-command external diff rather than changing global Git configuration.
- Use `difft --check-only --exit-code before.js after.js` when the question is whether supported syntax differs: exit 0 means no syntax change, exit 1 means a change, and exit 2 signals an invocation/read failure. Do not interpret every nonzero exit as a detected code change. Check the installed version's help if it behaves differently.
- Inspect language detection and any text/binary fallback. Structural diff is lossy: ignored whitespace can still matter in unsupported languages, generated artifacts, or downstream consumers. Retain the ordinary text diff for exact changes and patch application.
- When given one file containing conflict markers, `difft conflicted.js` compares the two sides. It neither resolves conflicts nor proves either side correct; use the repository's normal resolution and validation workflow.
- Review moved or reordered expressions for side effects. Similar syntax does not establish equal runtime behavior, authorization, data integrity, or performance. Validate affected callers and tests separately.

Report concrete changed expressions with file/line evidence, accompanying text changes, fallback/errors, and remaining behavior checks. Never use structural output as a patch or automatically suppress a security finding because the syntax check returned 0.

References: [Usage and exit codes](https://difftastic.wilfred.me.uk/usage.html), [Git integration](https://difftastic.wilfred.me.uk/git.html), and [Project FAQ](https://github.com/Wilfred/difftastic#readme).
