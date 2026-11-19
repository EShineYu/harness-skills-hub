---
name: tree-sitter-grammar-maintenance
description: Develop or debug Tree-sitter grammars, external scanners, corpus tests, and queries affected by syntax-tree changes.
---

# Tree-sitter Grammar Maintenance

1. Identify the grammar, pinned Tree-sitter CLI/runtime versions, generated parser policy, corpus tests, external scanner and downstream highlight/injection queries. This workflow changes parser behavior; ordinary structural searches belong to the project's existing search tooling.
2. Reproduce the smallest failing input with the existing parser and inspect its concrete syntax tree, ERROR/MISSING nodes and expected named fields. Include valid neighboring syntax and incomplete editor input in the corpus.
3. Resolve lexical ambiguity, precedence and associativity at the appropriate grammar rule. Use explicit conflicts only for intentional ambiguity; do not silence generation conflicts by adding unrelated alternatives or broad tokens.
4. Preserve node names, aliases and fields consumed by queries or bindings, or update the affected consumers together. For external scanners, verify serialized state, reset behavior and incremental reparsing as well as a fresh full parse.
5. Run the repository's generation command and `tree-sitter test` using its pinned CLI. Inspect generated changes, rerun affected queries and compare incremental edits with a clean parse. A successful parser generation alone does not prove the grammar accepts the intended language.

Keep grammar fixtures grounded in the language contract. Do not automatically rewrite expected corpus trees just to make tests pass; explain any intended tree-shape change.
