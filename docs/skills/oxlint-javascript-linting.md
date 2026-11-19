# oxlint-javascript-linting

## 中文

用途：配置或排查 Oxlint 规则、迁移边界及 JavaScript/TypeScript 项目的 CI 检查。

Codex、Claude Code 可复制单个目录；其他客户端按规则/只读上下文载入，未验证原生自动发现。详见[客户端安装说明](../../installers/client-install.md)。

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/software-engineering-development/oxlint-javascript-linting ~/.codex/skills/oxlint-javascript-linting
# 或 / or
cp -R skills/software-engineering-development/oxlint-javascript-linting ~/.claude/skills/oxlint-javascript-linting
```

使用示例：检查这个项目是否适合引入 Oxlint；保留 Oxlint 尚未覆盖的现有 ESLint 规则，先给出诊断基线和迁移范围。

来源证据：[oxc-project/oxc](https://github.com/oxc-project/oxc)，stars `23502`，检查时间 `2026-11-19T09:34:19.363512+00:00`；[GitHub API](https://api.github.com/repos/oxc-project/oxc)。

官方文档: https://oxc.rs/docs/guide/usage/linter.html

## English

Purpose: Configure or diagnose Oxlint rules, migration boundaries, and CI checks for JavaScript/TypeScript projects.

Copy one directory for Codex or Claude Code; use rules/read-only context for other clients. Native discovery is unverified. See the [client install guide](../../installers/client-install.md).

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/software-engineering-development/oxlint-javascript-linting ~/.codex/skills/oxlint-javascript-linting
# 或 / or
cp -R skills/software-engineering-development/oxlint-javascript-linting ~/.claude/skills/oxlint-javascript-linting
```

Example request: Review an Oxlint migration for this project; preserve ESLint rules without equivalents and establish the diagnostic baseline first.

Source evidence: [oxc-project/oxc](https://github.com/oxc-project/oxc), `23502` stars checked at `2026-11-19T09:34:19.363512+00:00`; [GitHub API](https://api.github.com/repos/oxc-project/oxc).

Official documentation: https://oxc.rs/docs/guide/usage/linter.html
