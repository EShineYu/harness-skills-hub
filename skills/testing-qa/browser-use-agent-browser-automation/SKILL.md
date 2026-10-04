---
name: browser-use-agent-browser-automation
description: Use when automating browser workflows with Browser Use, including navigation, extraction, and verification of authorized web tasks.
---

# Browser Use Agent Browser Automation

Run Browser Use with a bounded, evidence-first workflow:

1. Define the target site, allowed actions, account/session boundary, test data, and explicit stop conditions before launching a browser agent.
2. Prefer deterministic goals, domain allowlists, stable selectors, and short tasks; inspect the page state before every consequential action.
3. Keep authentication, payment, deletion, and other irreversible steps behind a human approval gate; never bypass access controls or anti-bot protections.
4. Capture the URL, relevant DOM or response evidence, screenshots, and agent errors while redacting tokens, cookies, and personal data.
5. Verify the final state independently with a page assertion, API check, or controlled fixture, then close sessions and report retries or unverified steps.

Do not use browser automation to access accounts or data without authorization, or to claim success from an agent message alone.
