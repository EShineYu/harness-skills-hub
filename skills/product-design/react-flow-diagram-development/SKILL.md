---
name: react-flow-diagram-development
description: Use when building, reviewing, or debugging interactive node-and-edge interfaces with React Flow.
---

# React Flow Diagram Development

1. Model node and edge identity, domain state, selection, and persistence separately from transient viewport and drag interactions.
2. Apply node and edge changes through the library change handlers or an equivalent immutable reducer, and validate connection rules before committing an edge.
3. Make custom nodes accessible: provide labels, keyboard-reachable controls, clear focus states, and handles whose direction and connection limits match the domain.
4. Memoize node types, callbacks, and derived data where needed; measure large-graph interaction before adding virtualization or other complexity.
5. Test create, reconnect, delete, undo or persistence behavior, invalid connections, viewport restoration, keyboard flow, and responsive rendering.

Do not mutate node or edge arrays in place or let a visual connection bypass domain validation and authorization.
