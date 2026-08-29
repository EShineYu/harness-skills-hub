---
name: ast-grep-structural-refactor
description: Use when searching, auditing, or refactoring code structurally with ast-grep across supported languages.
---

# ast-grep Structural Refactor

1. State the intended syntax and semantic boundary, then start with a read-only ast-grep scan restricted to the relevant language, paths, and generated-file exclusions.
2. Express the match as a precise rule; use constraints, relational rules, and utility rules when a plain pattern could overmatch.
3. Add representative positive and negative fixtures before applying a rewrite, including common formatting and nesting variants.
4. Preview every rewrite, preserve imports, comments, and formatting conventions, and inspect the diff for semantic changes ast matching cannot prove.
5. Run the affected formatter, type checks, tests, and a follow-up scan to confirm the old construct is gone only where intended.

Do not run a repository-wide rewrite from a broad pattern or treat a syntactic match as proof that the behavioral migration is safe.
