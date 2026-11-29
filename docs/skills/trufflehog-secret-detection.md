# trufflehog-secret-detection

## 中文

用途：使用 TruffleHog 扫描仓库、Git 历史、CI 产物、云存储或暴露来源，并安全处置已验证的凭据泄露发现。

客户端：Codex、Claude Code 可按以下命令复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 请按各自支持的规则或只读上下文加载 `SKILL.md`。本轮未验证原生发现。

安装示例：从仓库根目录执行，目标目录须不存在；已安装时先人工比较。复制 skill 不会安装其依赖工具。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/trufflehog-secret-detection" && cp -R skills/security/trufflehog-secret-detection "$HOME/.codex/skills/trufflehog-secret-detection"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/trufflehog-secret-detection" && cp -R skills/security/trufflehog-secret-detection "$HOME/.claude/skills/trufflehog-secret-detection"
```

来源证据：[trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog)，检查时 stars 为 29788，时间 2026-11-29T09:26:45.767438+00:00；实时证据见 [GitHub API](https://api.github.com/repos/trufflesecurity/trufflehog)。

官方文档：[TruffleHog Documentation](https://docs.trufflesecurity.com/)。

完整客户端说明：[客户端安装指南](../../installers/client-install.md)。

## English

Purpose: use TruffleHog to scan repositories, git history, CI artifacts, cloud storage, or exposed sources and safely triage verified credential findings.

Clients: copy one folder for Codex or Claude Code using the commands below. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native discovery was not tested in this audit.

Install example: run from the repository root with an absent destination; compare existing installations before updating. Copying a skill does not install its underlying tool.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/trufflehog-secret-detection" && cp -R skills/security/trufflehog-secret-detection "$HOME/.codex/skills/trufflehog-secret-detection"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/trufflehog-secret-detection" && cp -R skills/security/trufflehog-secret-detection "$HOME/.claude/skills/trufflehog-secret-detection"
```

Source evidence: [trufflesecurity/trufflehog](https://github.com/trufflesecurity/trufflehog), with 29788 stars at 2026-11-29T09:26:45.767438+00:00; live evidence is available from the [GitHub API](https://api.github.com/repos/trufflesecurity/trufflehog).

Official documentation: [TruffleHog Documentation](https://docs.trufflesecurity.com/).

Full client guidance: [Client Install Guide](../../installers/client-install.md).
