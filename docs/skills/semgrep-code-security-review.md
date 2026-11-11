# semgrep-code-security-review

## 中文

用途：对变更代码的可达路径和信任边界进行有证据的安全审查。

安装单个 skill（先创建父目录；目标已存在时先比较内容，避免覆盖本地定制）：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/semgrep-code-security-review ~/.codex/skills/semgrep-code-security-review
# Claude Code 可替换目标为 ~/.claude/skills/semgrep-code-security-review
```

Codex、Claude Code 可按各自配置加载 skill；其他客户端按[客户端安装指南](../../installers/client-install.md)引用所选 `SKILL.md`，不承诺原生发现。实际发现行为需在所用客户端验证。

使用时提供扫描范围、现有配置和 CI 命令；输出应包含发现证据、误报依据和未扫描范围。不要公开密钥值，不以扩大忽略范围代替修复。

来源：[上游仓库](https://github.com/semgrep/semgrep)；[GitHub API 证据](https://api.github.com/repos/semgrep/semgrep)。检查时间 `2026-11-11T09:35:02.350220+00:00`，stars `17604`。本包是本仓库维护的适配流程，不是上游官方发布的 skill。

## English

Purpose: Review reachable paths and trust boundaries in changed code with concrete evidence.

Install one skill (create parent folders first; compare an existing destination before copying to preserve local customizations):

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/semgrep-code-security-review ~/.codex/skills/semgrep-code-security-review
# For Claude Code use ~/.claude/skills/semgrep-code-security-review as the destination.
```

Codex and Claude Code can load skills according to their configuration. For other clients, reference the selected `SKILL.md` through the [client guide](../../installers/client-install.md); native discovery is not promised and must be verified in the actual client.

Provide scan scope, existing configuration and CI commands. Report finding evidence, false-positive rationale and unscanned scope. Never expose secret values or substitute broader ignores for fixes.

Source: [upstream repository](https://github.com/semgrep/semgrep); [GitHub API evidence](https://api.github.com/repos/semgrep/semgrep). Checked `2026-11-11T09:35:02.350220+00:00`, stars `17604`. This package is a locally maintained workflow adapter, not an upstream-published skill.
