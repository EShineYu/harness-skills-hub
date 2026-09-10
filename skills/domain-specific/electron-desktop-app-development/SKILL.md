---
name: electron-desktop-app-development
description: Use when designing, reviewing, debugging, packaging, or securing Electron desktop applications, including main, preload, renderer, IPC, signing, updates, and platform behavior.
---

# Electron Desktop App Development

Use this workflow for Electron applications:

1. Establish Electron and Chromium versions, supported platforms, process boundaries, bundle targets, signing, distribution channel, and updater assumptions.
2. Keep main, preload, and renderer responsibilities separate; expose a small typed preload API instead of direct Node access from renderer content.
3. Treat IPC as a security boundary: enable context isolation and sandboxing where supported, keep node integration disabled, validate payloads and senders, and authorize every privileged operation.
4. Review window lifecycle, navigation, CSP, external links, file handling, crash recovery, logging, and platform-specific paths together.
5. Verify development and packaged builds on affected platforms, including first launch, update recovery, deep links, and denied IPC cases.

Do not relax renderer security flags or expose generic filesystem, shell, or IPC bridges to fix a local integration problem.
