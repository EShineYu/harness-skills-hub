# mdbook-technical-documentation

## 中文

用途：使用 mdBook 编写、审查、构建和发布技术文档，覆盖章节导航、示例、预处理器和部署配置。

客户端：Codex、Claude Code 可按以下命令复制单个目录；Cursor、Gemini CLI、Cline/Roo Code、Continue、Windsurf、Aider 请按各自支持的规则或只读上下文加载 `SKILL.md`。本轮未验证原生发现。

安装示例：从仓库根目录执行，目标目录须不存在（包括符号链接）；已安装时先人工比较。复制 skill 不会安装其依赖工具。

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/mdbook-technical-documentation" && test ! -L "$HOME/.codex/skills/mdbook-technical-documentation" && cp -R skills/docs-knowledge/mdbook-technical-documentation "$HOME/.codex/skills/mdbook-technical-documentation"
```

```bash
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/mdbook-technical-documentation" && test ! -L "$HOME/.claude/skills/mdbook-technical-documentation" && cp -R skills/docs-knowledge/mdbook-technical-documentation "$HOME/.claude/skills/mdbook-technical-documentation"
```

来源证据：[rust-lang/mdBook](https://github.com/rust-lang/mdBook)，检查时 stars 为 22348，时间 2026-12-05T09:34:03.600464+00:00；实时证据见 [GitHub API](https://api.github.com/repos/rust-lang/mdBook)。

官方文档：[Documentation](https://rust-lang.github.io/mdBook/)。

完整客户端说明：[客户端安装指南](../../installers/client-install.md)。

## English

Purpose: Author, review, build, and publish technical documentation with mdBook, covering chapter navigation, examples, preprocessors, and deployment configuration.

Clients: copy one folder for Codex or Claude Code using the commands below. For Cursor, Gemini CLI, Cline/Roo Code, Continue, Windsurf, and Aider, load `SKILL.md` through supported rules or read-only context. Native discovery was not tested in this audit.

Install example: run from the repository root with an absent destination (including symlinks); compare existing installations before updating. Copying a skill does not install its underlying tool.

```bash
mkdir -p "$HOME/.codex/skills"
test ! -e "$HOME/.codex/skills/mdbook-technical-documentation" && test ! -L "$HOME/.codex/skills/mdbook-technical-documentation" && cp -R skills/docs-knowledge/mdbook-technical-documentation "$HOME/.codex/skills/mdbook-technical-documentation"
```

```bash
mkdir -p "$HOME/.claude/skills"
test ! -e "$HOME/.claude/skills/mdbook-technical-documentation" && test ! -L "$HOME/.claude/skills/mdbook-technical-documentation" && cp -R skills/docs-knowledge/mdbook-technical-documentation "$HOME/.claude/skills/mdbook-technical-documentation"
```

Source evidence: [rust-lang/mdBook](https://github.com/rust-lang/mdBook), with 22348 stars at 2026-12-05T09:34:03.600464+00:00; live evidence is available from the [GitHub API](https://api.github.com/repos/rust-lang/mdBook).

Official documentation: [Documentation](https://rust-lang.github.io/mdBook/).

Full client guidance: [Client Install Guide](../../installers/client-install.md).
