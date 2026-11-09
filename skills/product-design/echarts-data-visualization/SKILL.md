---
name: echarts-data-visualization
description: Use when implementing or debugging Apache ECharts charts, dataset mappings, updates, resize behavior, and accessible chart presentation.
---

# ECharts data visualization

1. Inspect the installed ECharts version, rendering backend, wrapper, dataset schema, and intended comparison before selecting series and coordinates.

2. Define units, dimensions, aggregation, missing-value behavior, and stable series identities explicitly. Use dataset and encode mappings when they clarify field ownership; do not silently turn missing values into zero.

3. Initialize only after the container has nonzero dimensions. Resize when its actual size changes and dispose the instance and observers on unmount; avoid duplicate initialization.

4. Understand setOption merge behavior before updating or removing series. Use stable ids and a deliberate replacement strategy when old series must disappear; preserve user zoom only when intended.

5. Treat tooltip and formatter content as untrusted when using HTML rendering. Provide meaningful labels, contrast, and an accessible text or table alternative to the chart.

6. Run build and data mapping tests, then render representative empty, large, and changing datasets in a browser. Check resize, hidden-to-visible containers, series removal, tooltip units, and disposal. Report visual acceptance gaps explicitly.

Consult the installed-version documentation before using APIs: https://echarts.apache.org/handbook/en/concepts/chart-size/
