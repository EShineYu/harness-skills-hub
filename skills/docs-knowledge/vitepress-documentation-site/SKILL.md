---
name: vitepress-documentation-site
description: Use when authoring, restructuring, or reviewing VitePress documentation sites, navigation, Markdown pages, Vue-enhanced content, themes, builds, or deployment configuration.
---

# VitePress Documentation Site

Use this workflow for VitePress documentation changes:

1. Identify the VitePress version, site root, config entrypoint, content layout, base path, package manager, and deployment target.
2. Keep navigation, sidebars, routes, slugs, locale structure, redirects, and generated links aligned with the information architecture.
3. Check Markdown front matter, links, anchors, assets, code groups, containers, and embedded Vue components for build-time and client-side failures.
4. Preserve a stable public URL when moving content; add redirects or release notes where published links can break.
5. Keep theme and component customizations compatible with the configured VitePress version and avoid duplicating built-in features.
6. Run the narrowest relevant docs build or link validation, then inspect changed routes in the generated site when possible.
7. Report changed routes, validation evidence, base-path assumptions, and any external links or translations needing review.

Do not reorganize navigation solely for visual symmetry when it makes task-oriented documentation harder to find.
