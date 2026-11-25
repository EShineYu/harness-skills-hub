# gitleaks-secret-scanning

## 中文

用途：排查密钥泄露、基线与例外，确认发现后执行凭据轮换。

从仓库根目录安装单个 skill；以下命令要求两个目标目录均不存在。已有安装须先备份并处理目标目录，避免复制成嵌套目录：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/gitleaks-secret-scanning ~/.codex/skills/gitleaks-secret-scanning
cp -R skills/security/gitleaks-secret-scanning ~/.claude/skills/gitleaks-secret-scanning
```

Codex、Claude Code 可按各自配置加载 skill；其他客户端按[客户端安装指南](../../installers/client-install.md)引用所选 `SKILL.md`，不承诺原生发现。实际发现行为需在所用客户端验证。

使用时提供扫描范围、现有配置和 CI 命令；输出应包含发现证据、误报依据和未扫描范围。不要公开密钥值，不以扩大忽略范围代替修复。

来源：[上游仓库](https://github.com/gitleaks/gitleaks)；[GitHub API 证据](https://api.github.com/repos/gitleaks/gitleaks)。检查时间 `2026-11-25T09:30:57.529439+00:00`，stars `31324`。本包是本仓库维护的适配流程，不是上游官方发布的 skill。

上游维护状态：官方 README 声明功能已完备，后续仅发布安全补丁，作者将重心转向 Betterleaks。Betterleaks 尚未达到本仓库收录门槛，见[候选观察](../../candidates/2026-11-25.md)。已有 Gitleaks 集成仍按其配置使用；迁移需单独评估规则与基线兼容性。

## English

Purpose: Triage leaked secrets, baselines and exceptions; rotate confirmed exposed credentials.

Install one skill from the repository root. Both destination folders must be absent. Back up and handle existing installations first to avoid nested copies:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/gitleaks-secret-scanning ~/.codex/skills/gitleaks-secret-scanning
cp -R skills/security/gitleaks-secret-scanning ~/.claude/skills/gitleaks-secret-scanning
```

Codex and Claude Code can load skills according to their configuration. For other clients, reference the selected `SKILL.md` through the [client guide](../../installers/client-install.md); native discovery is not promised and must be verified in the actual client.

Provide scan scope, existing configuration and CI commands. Report finding evidence, false-positive rationale and unscanned scope. Never expose secret values or substitute broader ignores for fixes.

Source: [upstream repository](https://github.com/gitleaks/gitleaks); [GitHub API evidence](https://api.github.com/repos/gitleaks/gitleaks). Checked `2026-11-25T09:30:57.529439+00:00`, stars `31324`. This package is a locally maintained workflow adapter, not an upstream-published skill.

Upstream maintenance: the official README declares feature completeness and security-patch-only future releases; the author is focusing on Betterleaks. Betterleaks is below this hub's inclusion threshold; see [candidate observations](../../candidates/2026-11-25.md). Continue using existing Gitleaks integrations with their configuration; evaluate rule and baseline compatibility separately before migration.
