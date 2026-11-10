# sqlfluff-sql-linting

## 中文

用途：配置 SQLFluff、定位 SQL 方言与模板错误、检查 SQL 风格；适用于 SQL 文件和 dbt 项目。先运行 lint，再在授权范围内 fix；不能以 lint 通过替代查询等价性验证。

从仓库根目录安装单个目录：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/testing-qa/sqlfluff-sql-linting ~/.codex/skills/sqlfluff-sql-linting
# Claude Code 改用 ~/.claude/skills/sqlfluff-sql-linting
```

使用示例：“使用 sqlfluff-sql-linting 检查当前 SQL 的方言、模板和 lint 错误，给出最小修复。”

Codex、Claude Code 使用目录安装；其他客户端通过支持的规则或上下文引用 SKILL.md，Aider 使用 `/read`。未逐客户端验证原生发现。参见[双语安装指南](../../installers/client-install.md)。

来源：[https://github.com/sqlfluff/sqlfluff](https://github.com/sqlfluff/sqlfluff)；**10018** stars，检查时间 `2026-11-10T09:36:54.489409+00:00`；[API 证据](https://api.github.com/repos/sqlfluff/sqlfluff)。[官方文档](https://docs.sqlfluff.com/en/stable/gettingstarted.html)。本技能为本仓库编写的适配流程，并非上游发布的 skill。

## English

Purpose: configure SQLFluff, diagnose SQL dialect and templating errors, and lint SQL files or dbt projects. Inspect lint results before scoped fixes; passing lint does not establish query equivalence.

Install one directory from the repository root:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/testing-qa/sqlfluff-sql-linting ~/.claude/skills/sqlfluff-sql-linting
# Codex uses ~/.codex/skills/sqlfluff-sql-linting
```

Example: “Use sqlfluff-sql-linting to inspect dialect, templating, and lint errors and propose minimal fixes.”

Codex and Claude Code use folder installation. Other clients can reference SKILL.md through supported rules/context; Aider uses `/read`. Native discovery has not been verified per client. See the [bilingual guide](../../installers/client-install.md).

Source: [https://github.com/sqlfluff/sqlfluff](https://github.com/sqlfluff/sqlfluff), **10018** stars checked at `2026-11-10T09:36:54.489409+00:00`; [API evidence](https://api.github.com/repos/sqlfluff/sqlfluff). [Official documentation](https://docs.sqlfluff.com/en/stable/gettingstarted.html). This is a hub-authored adapter, not an upstream-published skill.
