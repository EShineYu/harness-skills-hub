# mermaid-diagram-documentation

## 中文

用途：创建、审查和维护 Mermaid 图表，覆盖架构图、时序图、状态机、ER 模型及文档站点渲染。

客户端：Codex、Claude Code 可按以下命令复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 请按各自支持的规则或只读上下文加载 `SKILL.md`。本轮未验证原生发现。

安装示例：从仓库根目录执行，目标目录须不存在（包括符号链接）；已安装时先人工比较。复制 skill 不会安装其依赖工具。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/mermaid-diagram-documentation" && test ! -L "$HOME/.codex/skills/mermaid-diagram-documentation" && cp -R skills/docs-knowledge/mermaid-diagram-documentation "$HOME/.codex/skills/mermaid-diagram-documentation"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/mermaid-diagram-documentation" && test ! -L "$HOME/.claude/skills/mermaid-diagram-documentation" && cp -R skills/docs-knowledge/mermaid-diagram-documentation "$HOME/.claude/skills/mermaid-diagram-documentation"
```

来源证据：[mermaid-js/mermaid](https://github.com/mermaid-js/mermaid)，检查时 stars 为 91312，时间 2026-11-30T09:35:21.016978+00:00；实时证据见 [GitHub API](https://api.github.com/repos/mermaid-js/mermaid)。

官方文档：[Documentation](https://mermaid.js.org/)。

完整客户端说明：[客户端安装指南](../../installers/client-install.md)。

## English

Purpose: Create, review, and maintain Mermaid diagrams for architecture, sequence flows, state machines, ER models, and documentation-site rendering.

Clients: copy one folder for Codex or Claude Code using the commands below. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native discovery was not tested in this audit.

Install example: run from the repository root with an absent destination (including symlinks); compare existing installations before updating. Copying a skill does not install its underlying tool.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/mermaid-diagram-documentation" && test ! -L "$HOME/.codex/skills/mermaid-diagram-documentation" && cp -R skills/docs-knowledge/mermaid-diagram-documentation "$HOME/.codex/skills/mermaid-diagram-documentation"
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/mermaid-diagram-documentation" && test ! -L "$HOME/.claude/skills/mermaid-diagram-documentation" && cp -R skills/docs-knowledge/mermaid-diagram-documentation "$HOME/.claude/skills/mermaid-diagram-documentation"
```

Source evidence: [mermaid-js/mermaid](https://github.com/mermaid-js/mermaid), with 91312 stars at 2026-11-30T09:35:21.016978+00:00; live evidence is available from the [GitHub API](https://api.github.com/repos/mermaid-js/mermaid).

Official documentation: [Documentation](https://mermaid.js.org/).

Full client guidance: [Client Install Guide](../../installers/client-install.md).
