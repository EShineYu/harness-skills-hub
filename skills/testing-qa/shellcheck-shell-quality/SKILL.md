---
name: shellcheck-shell-quality
description: Use when writing, reviewing, or debugging POSIX shell or Bash scripts for quoting, portability, error handling, security, and maintainability.
---

# ShellCheck Shell Quality

Review shell scripts as strict input and process boundaries:

1. Identify the shell dialect, execution mode, trusted inputs, filesystem effects, subprocesses, and supported platforms.
2. Run ShellCheck with the project configuration; classify warnings instead of suppressing them without a local reason.
3. Check quoting, word splitting, globbing, arrays, command substitutions, pipelines, exit status, traps, temporary files, and cleanup.
4. Review permissions, path handling, untrusted data, `eval`, privilege changes, race windows, and secret exposure.
5. Verify with focused fixtures, mocked commands, shell-format checks, and failure-path tests under the supported shell versions.
6. Report portability assumptions, ignored diagnostics, destructive operations, and untested environment branches.

Prefer explicit arrays, narrow command scope, and fail-closed cleanup over stringly-typed command construction.
