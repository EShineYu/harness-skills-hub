---
name: mkdocs-documentation-site-maintenance
description: Use when maintaining MkDocs documentation sites, navigation, Markdown pages, plugins, theme config, links, redirects, and documentation build quality.
---

# MkDocs Documentation Site Maintenance

Use this workflow for MkDocs documentation work:

1. Identify `mkdocs.yml`, theme, plugins, nav structure, docs directory, redirects, versioning, and deployment path.
2. Separate content accuracy, navigation ergonomics, Markdown syntax, link health, asset paths, search behavior, and build configuration.
3. Keep information architecture stable unless the requested change requires nav or URL movement.
4. Prefer small page-local edits and explicit redirects when renaming or moving pages.
5. Check code blocks, admonitions, tables, anchors, images, and cross-links against the active theme and plugin set.
6. Verify with `mkdocs build` or the repository's documented docs-build command.
7. Report broken external links, unverified screenshots, redirects not tested in production, and content that needs domain-owner review.

Do not rewrite docs tone, taxonomy, or URLs broadly without an explicit migration plan.
