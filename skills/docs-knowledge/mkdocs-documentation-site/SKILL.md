---
name: mkdocs-documentation-site
description: Use when creating, reviewing, or debugging MkDocs documentation sites, mkdocs.yml navigation, Markdown pages, Material theme settings, plugins, search, links, diagrams, or docs deployment.
---

# MkDocs Documentation Site

Use MkDocs to keep documentation navigable, buildable, and tied to source truth:

1. Identify the audience, docs root, `mkdocs.yml`, theme, plugins, navigation structure, and deployment target.
2. Keep page titles, nav labels, links, images, diagrams, code blocks, and admonitions consistent with the site style.
3. Check local build output for missing files, broken links, duplicate headings, plugin errors, and search/index behavior.
4. Separate user guides, API references, ADRs, runbooks, and generated docs so each has a clear maintenance owner.
5. Preserve bilingual or localized content structure when the repository already has one.
6. Validate with `mkdocs build` or the repository's documented docs command before claiming the site is ready.

Do not rewrite docs into marketing copy when the site is meant for engineering reference or operations.
