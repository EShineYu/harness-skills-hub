---
name: lit-web-component-development
description: Use when implementing or debugging Lit custom elements, reactive properties, events, and shadow DOM integration.
---

# Lit Web Components development

1. Inspect the installed Lit version, custom-element registration, build configuration, and framework consumers before choosing decorators or static property declarations.

2. Distinguish reactive properties from HTML attributes. Use attribute conversion deliberately; avoid reflecting objects or sensitive values into attributes. Internal state should not become a public attribute.

3. Prefer immutable assignments for object and array properties so updates are observed. Read rendered DOM after updateComplete; keep derived values in render or willUpdate rather than creating update loops.

4. Emit documented CustomEvent payloads. Choose bubbles and composed according to the consumer boundary, especially across shadow roots; do not expose internal implementation events accidentally.

5. Use escaped template bindings for untrusted text. Avoid unsafeHTML unless sanitization is explicitly established. Pair external listeners and observers with lifecycle cleanup.

6. Run the existing component tests and build. Exercise attribute/property conversion, asynchronous updates, keyboard accessibility, and events from an actual consuming page; report browser coverage separately from unit checks.

Consult the installed-version documentation before using APIs: https://lit.dev/docs/components/properties/
