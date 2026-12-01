---
name: git-cliff-changelog-generation
description: Use when generating or reviewing changelogs from Git history with git-cliff, including commit selection, tag boundaries, and cliff.toml templates. This covers changelog content, not automated version bumps, tags, package publishing, or deployment.
---

# git-cliff Changelog Generation

Inspect `git-cliff --version`, repository release conventions, `cliff.toml`, available tags, and the requested release range. Establish whether the task is an unreleased preview, a historical release, or a proposed version heading.

1. Compare the intended commits with `git log` before generation. Verify tag patterns, ancestry, merge handling, and any shallow-checkout history limits. Missing tags or filtered commit messages can silently omit user-visible changes.
2. Use repository configuration rather than a replacement template. Preview with `git-cliff --no-exec --unreleased` for commits since the latest matching release; read installed help for explicit ranges and version-specific selection flags. Use `--no-exec` when configuration is untrusted: preprocessors/postprocessors may execute external commands. Review and trust such commands before enabling them. Generate to stdout or a temporary file before editing an existing changelog.
3. Audit grouping, breaking-change markers and footers, conventional/nonconventional commits, skipped maintenance entries, links, and duplicate merge/squash entries. Explain omissions that matter to consumers; do not invent changes from commit titles.
4. A proposed `--tag` value labels generated release content; it does not create a Git tag. Treat tagging, version bumps, publishing, and deployment as separate requested operations. Avoid remote enrichment/API credentials unless needed; never include credentials in notes.
5. Compare generated entries with the selected history, preserving existing curated prose and older releases. Once content is correct, write only the requested changelog section and inspect the complete text diff. If configuration changes, preview both the current and a prior release for regressions.

Acceptance: every in-scope feature/fix/breaking change is accounted for, excluded commits are explained, headings and links match release policy, and rerunning against unchanged history/configuration is stable. Report tool version, range/tags, configuration, output location, and unperformed publishing steps.

References: [Usage examples](https://git-cliff.org/docs/usage/examples/) and [Configuration](https://git-cliff.org/docs/configuration/).
