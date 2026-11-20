---
name: fzf-selection-workflows
description: Build fzf selection pipelines for files and command output. Use when adding interactive fuzzy selection, noninteractive filters, previews, or safe filename handoff.
---

# Fzf Selection Workflows

1. Inspect the installed `fzf --version`, shell, producer command and whether an interactive terminal is available. Read the matching manual before choosing flags. Inspect `FZF_DEFAULT_COMMAND` and `FZF_DEFAULT_OPTS`; they can change inputs or execute bindings/previews.
2. Define the candidate set independently of fuzzy matching. Respect repository exclusions and use a narrowly scoped producer such as `rg --files`; fzf selection is not a complete repository search or an authorization check.
3. For arbitrary filenames, use a NUL-delimited producer and fzf's `--read0 --print0`, then a consumer that preserves NUL boundaries. Keep display fields separate from the original record. Do not split selections on whitespace or interpolate them as shell syntax.
4. Start with selection only. Preview commands and execute bindings run processes; restrict previews to expected file records and quote placeholders according to the installed version's manual. Require the user's requested action before attaching deletion, deployment or other side effects to a selection.
5. For automation without a terminal, use `--filter` with explicit input, or report that human selection is required. A filter is not evidence that terminal UI, key bindings or previews work.
6. Verify a match, no match, cancellation and unusual filenames. Preserve no-selection/cancel/error distinctions and ensure no downstream command runs on an unintended empty selection. Pin ordering explicitly when scripts depend on it.

Example discovery pipeline: `rg --files -0 | fzf --read0 --print0`. Inspect the output safely before connecting an action. Report candidate source, environment overrides, terminal requirements and untested interactive behavior.
