---
name: astro-content-site-maintenance
description: Use when building, reviewing, or debugging Astro content sites, content collections, MDX, islands, adapters, routing, or static builds.
---

# Astro Content Site Maintenance

Use this workflow for Astro sites:

1. Identify the Astro version, adapter, output mode, integrations, content collections, MDX usage, and deployment target.
2. Keep static, server-rendered, and client island behavior separate; do not hydrate components unless interactivity requires it.
3. Validate content schemas, frontmatter, routes, image handling, links, redirects, and generated metadata together.
4. Check build-time data access and environment variables before assuming behavior will match local dev.
5. Verify with the repository's `astro check`, lint, build, and a focused route preview when available.
6. Report any unverified adapter, hosting, prerendering, or content source assumption.

Do not replace Astro conventions with framework-specific patterns unless the project already uses that integration.
