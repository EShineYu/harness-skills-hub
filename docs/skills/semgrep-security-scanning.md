# semgrep-security-scanning

## 中文

用途：配置与运行扫描、测试自定义规则并处理误报和 CI 门禁。

从仓库根目录安装单个 skill；以下命令要求两个目标目录均不存在。已有安装须先备份并处理目标目录，避免复制成嵌套目录：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/semgrep-security-scanning ~/.codex/skills/semgrep-security-scanning
cp -R skills/security/semgrep-security-scanning ~/.claude/skills/semgrep-security-scanning
```

Codex、Claude Code 可按各自配置加载 skill；其他客户端按[客户端安装指南](../../installers/client-install.md)引用所选 `SKILL.md`，不承诺原生发现。实际发现行为需在所用客户端验证。

使用时提供扫描范围、现有配置和 CI 命令；输出应包含发现证据、误报依据和未扫描范围。不要公开密钥值，不以扩大忽略范围代替修复。

来源：[上游仓库](https://github.com/semgrep/semgrep)；[GitHub API 证据](https://api.github.com/repos/semgrep/semgrep)。检查时间 `2026-11-25T09:30:58.216222+00:00`，stars `17934`。本包是本仓库维护的适配流程，不是上游官方发布的 skill。

## English

Purpose: Configure scans, test custom rules, and triage false positives and CI gates.

Install one skill from the repository root. Both destination folders must be absent. Back up and handle existing installations first to avoid nested copies:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/semgrep-security-scanning ~/.codex/skills/semgrep-security-scanning
cp -R skills/security/semgrep-security-scanning ~/.claude/skills/semgrep-security-scanning
```

Codex and Claude Code can load skills according to their configuration. For other clients, reference the selected `SKILL.md` through the [client guide](../../installers/client-install.md); native discovery is not promised and must be verified in the actual client.

Provide scan scope, existing configuration and CI commands. Report finding evidence, false-positive rationale and unscanned scope. Never expose secret values or substitute broader ignores for fixes.

Source: [upstream repository](https://github.com/semgrep/semgrep); [GitHub API evidence](https://api.github.com/repos/semgrep/semgrep). Checked `2026-11-25T09:30:58.216222+00:00`, stars `17934`. This package is a locally maintained workflow adapter, not an upstream-published skill.
