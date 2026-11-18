# gitleaks-secret-scanning

## 中文

用途：排查密钥泄露、基线与例外，确认发现后执行凭据轮换。

安装单个 skill（先创建父目录；目标已存在时先比较内容，避免覆盖本地定制）：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/gitleaks-secret-scanning ~/.codex/skills/gitleaks-secret-scanning
# Claude Code 可替换目标为 ~/.claude/skills/gitleaks-secret-scanning
```

Codex、Claude Code 可按各自配置加载 skill；其他客户端按[客户端安装指南](../../installers/client-install.md)引用所选 `SKILL.md`，不承诺原生发现。实际发现行为需在所用客户端验证。

使用时提供扫描范围、现有配置和 CI 命令；输出应包含发现证据、误报依据和未扫描范围。不要公开密钥值，不以扩大忽略范围代替修复。

来源：[上游仓库](https://github.com/gitleaks/gitleaks)；[GitHub API 证据](https://api.github.com/repos/gitleaks/gitleaks)。检查时间 `2026-11-18T09:32:52.812259+00:00`，stars `31155`。本包是本仓库维护的适配流程，不是上游官方发布的 skill。

## English

Purpose: Triage leaked secrets, baselines and exceptions; rotate confirmed exposed credentials.

Install one skill (create parent folders first; compare an existing destination before copying to preserve local customizations):

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/gitleaks-secret-scanning ~/.codex/skills/gitleaks-secret-scanning
# For Claude Code use ~/.claude/skills/gitleaks-secret-scanning as the destination.
```

Codex and Claude Code can load skills according to their configuration. For other clients, reference the selected `SKILL.md` through the [client guide](../../installers/client-install.md); native discovery is not promised and must be verified in the actual client.

Provide scan scope, existing configuration and CI commands. Report finding evidence, false-positive rationale and unscanned scope. Never expose secret values or substitute broader ignores for fixes.

Source: [upstream repository](https://github.com/gitleaks/gitleaks); [GitHub API evidence](https://api.github.com/repos/gitleaks/gitleaks). Checked `2026-11-18T09:32:52.812259+00:00`, stars `31155`. This package is a locally maintained workflow adapter, not an upstream-published skill.
