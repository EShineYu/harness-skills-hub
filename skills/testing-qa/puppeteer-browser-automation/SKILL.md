---
name: puppeteer-browser-automation
description: Use when building or reviewing Puppeteer browser automation, end-to-end tests, screenshots, PDFs, or Chromium diagnostics.
---

# Puppeteer Browser Automation

Use this workflow for Puppeteer tasks:

1. Define the user journey, browser/version, viewport, auth state, test data, and cleanup requirements.
2. Prefer accessible roles, labels, and stable test IDs over brittle CSS or text selectors.
3. Make waits explicit around navigation, network idle, locators, and assertions; avoid arbitrary sleeps.
4. Isolate browser contexts, control permissions and external calls, and keep secrets out of traces, screenshots, and logs.
5. Capture screenshots, PDFs, console output, and traces only when they answer a specific failure hypothesis.
6. Run the smallest deterministic path first, then report environment, evidence, flaky behavior, and untested browsers.

Do not weaken production authentication or anti-bot controls merely to make a test pass.
