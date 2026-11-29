# sops-secrets-management

## 中文

用途：使用 SOPS、age、云 KMS 或 PGP 设计、审查和运维加密配置与密钥，降低明文暴露风险。

客户端：Codex、Claude Code 可按以下命令复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 请按各自支持的规则或只读上下文加载 `SKILL.md`。本轮未验证原生发现。

安装示例：从仓库根目录执行，目标目录须不存在；已安装时先人工比较。复制 skill 不会安装其依赖工具。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/sops-secrets-management" && cp -R skills/security/sops-secrets-management "$HOME/.codex/skills/sops-secrets-management"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/sops-secrets-management" && cp -R skills/security/sops-secrets-management "$HOME/.claude/skills/sops-secrets-management"
```

来源证据：[getsops/sops](https://github.com/getsops/sops)，检查时 stars 为 23898，时间 2026-11-29T09:26:45.775937+00:00；实时证据见 [GitHub API](https://api.github.com/repos/getsops/sops)。

官方文档：[SOPS Documentation](https://getsops.io/docs/)。

完整客户端说明：[客户端安装指南](../../installers/client-install.md)。

## English

Purpose: design, review, and operate encrypted configuration and secrets with SOPS, age, cloud KMS, or PGP while minimizing plaintext exposure.

Clients: copy one folder for Codex or Claude Code using the commands below. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native discovery was not tested in this audit.

Install example: run from the repository root with an absent destination; compare existing installations before updating. Copying a skill does not install its underlying tool.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/sops-secrets-management" && cp -R skills/security/sops-secrets-management "$HOME/.codex/skills/sops-secrets-management"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/sops-secrets-management" && cp -R skills/security/sops-secrets-management "$HOME/.claude/skills/sops-secrets-management"
```

Source evidence: [getsops/sops](https://github.com/getsops/sops), with 23898 stars at 2026-11-29T09:26:45.775937+00:00; live evidence is available from the [GitHub API](https://api.github.com/repos/getsops/sops).

Official documentation: [SOPS Documentation](https://getsops.io/docs/).

Full client guidance: [Client Install Guide](../../installers/client-install.md).
