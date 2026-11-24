# duckdb-analytics-review

## 中文

用途：用于构建、审查或调试 DuckDB 分析 SQL 和数据管道，覆盖本地文件、数据框、扩展和持久化数据库。

Codex、Claude Code 可复制目录安装；其他客户端按支持的规则/上下文引用，Aider 使用 `/read`。未逐客户端验证原生发现。参见[安装指南](../../installers/client-install.md)。

安装示例（从仓库根目录执行，目标 skill 目录须尚不存在）：

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/data-ai-ml/duckdb-analytics-review "$HOME/.codex/skills/duckdb-analytics-review"
cp -R skills/data-ai-ml/duckdb-analytics-review "$HOME/.claude/skills/duckdb-analytics-review"
```

来源证据：`duckdb/duckdb`，检查时 stars 为 `43283`，时间 `2026-11-24T09:33:01.379600+00:00`。

官方文档：<https://duckdb.org/docs/current/>

## English

Purpose: use this skill to build, review, or debug DuckDB analytical SQL and pipelines over local files, data frames, extensions, or persisted databases.

Codex and Claude Code use folder installation; other clients use supported rules/context and Aider uses `/read`. Native discovery was not verified per client. See the [install guide](../../installers/client-install.md).

Install example (run from the repository root; the target skill folders must not exist yet):

```bash
mkdir -p "$HOME/.codex/skills" "$HOME/.claude/skills"
cp -R skills/data-ai-ml/duckdb-analytics-review "$HOME/.codex/skills/duckdb-analytics-review"
cp -R skills/data-ai-ml/duckdb-analytics-review "$HOME/.claude/skills/duckdb-analytics-review"
```

Source evidence: `duckdb/duckdb`, `43283` stars at `2026-11-24T09:33:01.379600+00:00`.

Official documentation: <https://duckdb.org/docs/current/>

来源 / Source: https://github.com/duckdb/duckdb

证据 / Evidence: https://api.github.com/repos/duckdb/duckdb
