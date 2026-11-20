---
name: ripgrep-repository-search
description: Search code and enumerate repository files with ripgrep. Use when diagnosing missing search results, ignore rules, literal patterns, or machine-readable search output.
---

# Ripgrep Repository Search

1. Identify the repository root, requested file scope and installed `rg --version`. Inspect project ignore files and `RIPGREP_CONFIG_PATH`; use `rg --no-config` for a reproducible diagnostic baseline.
2. Enumerate with `rg --files` before concluding that a symbol is absent. By default, ignored and hidden files are excluded and symlinks are not followed. Explain exclusions; widen only the necessary paths. `--hidden` does not disable ignore rules, and `--no-ignore` does not itself include hidden files.
3. Use `rg -n -F -e 'literal' -- path` for literal input, or an intentional regex with `-e`. Keep the working directory and glob scope explicit. Do not concatenate untrusted patterns or filenames into shell code.
4. Use `--json` for structured match events or `--files -0` for NUL-delimited filenames. Preserve delimiters through downstream consumers; line-based loops break filenames containing newlines. `-l` lists matching files; `--files` enumerates searchable files without evaluating a pattern.
5. Check exit status: 0 indicates a match, 1 no match, and 2 an error. Diagnose unreadable paths and invalid expressions instead of converting all failures into an empty result; `--quiet` has different early-exit error behavior.
6. Reproduce the search against a known match, a known absence, ignored/hidden files and a filename containing spaces. Inspect content before editing; a search result alone does not establish a complete call chain.

Avoid broad hidden-file scans of home directories or printing credentials. Report searched roots, exclusions, command, status and remaining uncertainty.
