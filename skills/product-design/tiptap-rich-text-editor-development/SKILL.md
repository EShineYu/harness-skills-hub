---
name: tiptap-rich-text-editor-development
description: Use when building, reviewing, migrating, or debugging Tiptap rich-text editors, including extensions, schema, commands, persistence, collaboration, and framework integration.
---

# Tiptap Rich Text Editor Development

Use this workflow for Tiptap editors:

1. Define the document schema, required extensions, allowed marks and nodes, serialization format, migration policy, and framework lifecycle before introducing editor UI.
2. Keep custom extensions and commands deterministic; account for transactions, selections, undo history, command enablement, and preventing update loops between editor state and application state.
3. Separate storage and presentation concerns: validate persisted JSON, explicitly define HTML import/export rules, and preserve backward compatibility for existing documents.
4. For collaboration, establish the ownership and access model, provider lifecycle, awareness data, reconnection behavior, and conflict expectations before enabling shared editing.
5. Exercise focused interaction tests for formatting, paste, keyboard navigation, selection, persistence round trips, and any collaboration or server-rendering boundary affected by the change.

Do not render untrusted HTML directly, send document contents to external AI or collaboration services without authorization, or change schema semantics without a migration and recovery plan.
