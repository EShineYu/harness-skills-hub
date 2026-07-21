---
name: mermaid-diagram-documentation
description: Use when creating, reviewing, or maintaining Mermaid diagrams for architecture, sequence flows, state machines, ER models, documentation, ADRs, GitHub Markdown, or rendered docs sites.
---

# Mermaid Diagram Documentation

Use Mermaid diagrams to clarify system behavior while keeping docs maintainable:

1. Identify the diagram purpose, audience, source-of-truth code paths, and renderer target such as GitHub Markdown or a docs site.
2. Choose the simplest diagram type that fits the question: flowchart, sequence, state, class, ER, journey, timeline, or C4-style layout.
3. Keep node labels short, quote labels with punctuation, and avoid diagrams that duplicate prose without adding structure.
4. Verify that names, directions, branches, and failure paths match the current implementation or agreed design.
5. Check renderer compatibility, fenced-code syntax, escaping, theme constraints, and dark/light readability.
6. Update surrounding text only enough to explain what the diagram proves and where the source details live.

Do not invent architecture in a diagram when the code, docs, or runtime evidence disagree.
