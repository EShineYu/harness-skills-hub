---
name: openbb-financial-data-analysis
description: Use when designing, reviewing, debugging, or operating OpenBB financial-data workflows, provider integrations, time-series analysis, and reproducible research outputs.
---

# OpenBB Financial Data Analysis

1. State the research question, instrument universe, timezone, frequency, corporate-action assumptions, provider, and acceptable data freshness before querying.
2. Keep provider credentials and rate limits explicit; record source, retrieval time, query parameters, units, currency, and missing-data behavior with every result.
3. Separate raw market data, normalized features, signals, and presentation; make survivorship, look-ahead, selection, and leakage risks visible in the analysis.
4. Validate prices, fundamentals, macro series, and derived metrics against an independent source or invariant, and preserve a reproducible snapshot for debugging.
5. Report uncertainty, provider outages, stale values, and backtest assumptions; never present exploratory or simulated results as investment advice or execution confirmation.

Do not hard-code secrets, mix adjusted and unadjusted series without labeling them, or infer live trading success from an unreproducible backtest.
