---
name: infracost-cloud-cost-review
description: Use when estimating, reviewing, or governing cloud infrastructure cost with Infracost, including Terraform plans, usage assumptions, budgets, and CI policy gates.
---

# Infracost Cloud Cost Review

1. Identify the IaC source, cloud account or pricing context, environment, currency, billing period, usage assumptions, and cost owner.
2. Generate a baseline and proposed estimate from the exact plan or configuration; preserve resource addresses and distinguish price changes from usage changes.
3. Check provider regions, commitment discounts, free tiers, shared resources, data transfer, storage growth, and unpriced or unsupported resources.
4. Compare the delta against budgets and policy thresholds, then route exceptions through an explicit owner and expiry rather than silently suppressing them.
5. Report inputs, pricing timestamp, assumptions, baseline/proposed totals, largest drivers, uncertainty, policy result, and follow-up evidence.

Do not treat an estimate as a bill, or approve production changes without reviewing pricing assumptions and unpriced resources.
