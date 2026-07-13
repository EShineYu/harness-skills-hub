---
name: jupyter-notebook-reproducibility
description: Use when reviewing, cleaning, or debugging Jupyter notebooks for reproducible analysis, ordered execution, hidden state, dependencies, outputs, data provenance, or conversion to scripts.
---

# Jupyter Notebook Reproducibility

Use notebook workflows with enough structure that results can be rerun and reviewed:

1. Identify the notebook purpose, data inputs, environment, kernel, dependency lock, execution order, and expected outputs.
2. Check for hidden state from out-of-order cells, stale outputs, manual edits, global variables, randomness, and local file assumptions.
3. Separate exploration cells from reproducible pipeline cells, and preserve narrative context for data decisions.
4. Validate data loading, cleaning, transformations, metrics, plots, and exported artifacts against documented inputs.
5. Prefer deterministic seeds, relative paths, parameter cells, and small representative fixtures when tests are possible.
6. Re-run the notebook, selected cells, or converted script when feasible, and report exactly what was executed.

Do not trust displayed outputs unless the execution path that produced them is current and reproducible.
