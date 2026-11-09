---
name: solidjs-reactive-ui-development
description: Use when building or debugging SolidJS components, signals, effects, stores, and reactive resource flows.
---

# SolidJS reactive UI development

1. Inspect the installed Solid version, router, SSR setup, and current state conventions. Keep framework and SolidStart APIs distinct.

2. Read signal accessors inside a tracking scope. Avoid destructuring reactive props or evaluating accessors once outside tracking when later changes must propagate.

3. Use memos for derived values and effects for external side effects. Avoid effects that write back into their own dependencies; use functional setters when deriving from previous state.

4. Choose signals for independent values and stores for structured state; use the store setter instead of mutating nested objects without reactive tracking.

5. Use onCleanup for subscriptions, timers, and listeners. Model resource loading and error states explicitly and avoid browser globals during SSR.

6. Validate with the existing build and tests, then change inputs in a real page to verify derived updates, conditional rendering, loading/error behavior, and cleanup after unmount. Report SSR verification only when exercised.

Consult the installed-version documentation before using APIs: https://docs.solidjs.com/concepts/signals
