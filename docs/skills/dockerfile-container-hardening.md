# dockerfile-container-hardening

## 中文

用途：用于审查 Dockerfile、容器镜像、构建阶段、基础镜像、包安装、运行用户、secret 暴露和供应链加固，参考 Hadolint 风格检查。

Codex、Claude Code 可复制目录安装；其他客户端按支持的规则/上下文引用，Aider 使用 `/read`。未逐客户端验证原生发现。参见[安装指南](../../installers/client-install.md)。

安装示例：

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/dockerfile-container-hardening ~/.codex/skills/dockerfile-container-hardening
```

来源证据：`hadolint/hadolint`，检查时 stars 为 `12522`，时间 `2026-11-10T09:36:56.398317+00:00`。

## English

Purpose: review Dockerfiles, container images, build stages, base images, package installation, runtime users, secret exposure, and supply-chain hardening with Hadolint-style checks.

Codex and Claude Code use folder installation; other clients use supported rules/context and Aider uses `/read`. Native discovery was not verified per client. See the [install guide](../../installers/client-install.md).

Install example:

```bash
mkdir -p ~/.codex/skills ~/.claude/skills
cp -R skills/security/dockerfile-container-hardening ~/.codex/skills/dockerfile-container-hardening
```

Source evidence: `hadolint/hadolint`, `12522` stars at `2026-11-10T09:36:56.398317+00:00`.

来源 / Source: https://github.com/hadolint/hadolint

证据 / Evidence: https://api.github.com/repos/hadolint/hadolint
