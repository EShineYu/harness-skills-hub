# trivy-security-scan

## 中文

用途：对指定制品执行聚焦扫描，按可利用性与修复条件分诊。

安装单个 skill（先创建父目录；目标已存在时先比较内容，避免覆盖本地定制）：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/trivy-security-scan ~/.codex/skills/trivy-security-scan
# Claude Code 可替换目标为 ~/.claude/skills/trivy-security-scan
```

Codex、Claude Code 可按各自配置加载 skill；其他客户端按[客户端安装指南](../../installers/client-install.md)引用所选 `SKILL.md`，不承诺原生发现。实际发现行为需在所用客户端验证。

使用时提供扫描范围、现有配置和 CI 命令；输出应包含发现证据、误报依据和未扫描范围。不要公开密钥值，不以扩大忽略范围代替修复。

来源：[上游仓库](https://github.com/aquasecurity/trivy)；[GitHub API 证据](https://api.github.com/repos/aquasecurity/trivy)。检查时间 `2026-11-18T09:32:52.772718+00:00`，stars `39495`。本包是本仓库维护的适配流程，不是上游官方发布的 skill。

## English

Purpose: Run focused artifact scans and triage exploitability and available fixes.

Install one skill (create parent folders first; compare an existing destination before copying to preserve local customizations):

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/trivy-security-scan ~/.codex/skills/trivy-security-scan
# For Claude Code use ~/.claude/skills/trivy-security-scan as the destination.
```

Codex and Claude Code can load skills according to their configuration. For other clients, reference the selected `SKILL.md` through the [client guide](../../installers/client-install.md); native discovery is not promised and must be verified in the actual client.

Provide scan scope, existing configuration and CI commands. Report finding evidence, false-positive rationale and unscanned scope. Never expose secret values or substitute broader ignores for fixes.

Source: [upstream repository](https://github.com/aquasecurity/trivy); [GitHub API evidence](https://api.github.com/repos/aquasecurity/trivy). Checked `2026-11-18T09:32:52.772718+00:00`, stars `39495`. This package is a locally maintained workflow adapter, not an upstream-published skill.
