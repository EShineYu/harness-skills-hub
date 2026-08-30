---
name: tldraw-infinite-canvas-development
description: Use when implementing or reviewing React infinite-canvas experiences with the tldraw SDK.
---

# tldraw Infinite Canvas Development

1. Define the user task, shape vocabulary, persistence boundary, collaboration needs, and accessibility expectations before adding a canvas or custom tools.
2. Start from the supported tldraw integration path and contain the editor in an explicitly sized layout; keep application state separate from transient editor state.
3. Model custom shapes, bindings, tools, and migrations deliberately; validate old records and asset references when evolving persisted documents.
4. Treat collaboration, file uploads, and synchronization as explicit product boundaries: authorize access, constrain asset handling, and make offline or conflict behavior visible.
5. Exercise keyboard, pointer, selection, undo/redo, serialization, and reload flows with realistic diagrams before accepting the implementation.

Do not store unvalidated canvas records or rely on screen coordinates as durable business data.
