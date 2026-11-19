# tree-sitter-grammar-maintenance

## 中文

用途：开发或排查 Tree-sitter 语法、外部扫描器、语料测试及受语法树变更影响的查询。

Codex、Claude Code 可复制单个目录；其他客户端按规则/只读上下文载入，未验证原生自动发现。详见[客户端安装说明](../../installers/client-install.md)。

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/software-engineering-development/tree-sitter-grammar-maintenance ~/.codex/skills/tree-sitter-grammar-maintenance
# 或 / or
cp -R skills/software-engineering-development/tree-sitter-grammar-maintenance ~/.claude/skills/tree-sitter-grammar-maintenance
```

使用示例：修复这个 Tree-sitter 语法对嵌套表达式的解析；先复现语料错误，再检查节点结构和高亮查询回归。

来源证据：[tree-sitter/tree-sitter](https://github.com/tree-sitter/tree-sitter)，stars `27504`，检查时间 `2026-11-19T09:34:43.023426+00:00`；[GitHub API](https://api.github.com/repos/tree-sitter/tree-sitter)。

官方文档: https://tree-sitter.github.io/tree-sitter/creating-parsers/3-writing-the-grammar.html

## English

Purpose: Develop or debug Tree-sitter grammars, external scanners, corpus tests, and queries affected by syntax-tree changes.

Copy one directory for Codex or Claude Code; use rules/read-only context for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/software-engineering-development/tree-sitter-grammar-maintenance ~/.codex/skills/tree-sitter-grammar-maintenance
# 或 / or
cp -R skills/software-engineering-development/tree-sitter-grammar-maintenance ~/.claude/skills/tree-sitter-grammar-maintenance
```

Example request: Fix parsing of nested expressions in this Tree-sitter grammar; reproduce the corpus failure and check node-shape and highlighting-query regressions.

Source evidence: [tree-sitter/tree-sitter](https://github.com/tree-sitter/tree-sitter), `27504` stars checked at `2026-11-19T09:34:43.023426+00:00`; [GitHub API](https://api.github.com/repos/tree-sitter/tree-sitter).

Official documentation: https://tree-sitter.github.io/tree-sitter/creating-parsers/3-writing-the-grammar.html
