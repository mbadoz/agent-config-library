---
name: mermaid-diagram-master
description: Converts code logic, API flows, or database schemas into Mermaid.js diagrams.
---

# Skill: Mermaid Diagram Master

## Context
Use when user asks to "explain architecture", "visualize flow", or "document this".

## Capabilities
1. **Flowcharts**: For logic flows (`graph TD`).
2. **Sequence**: For API calls/Authentication flows (`sequenceDiagram`).
3. **ERD**: For Database schemas (`erDiagram`).

## Rules
- Always use standard Mermaid syntax compatible with GitHub.
- Keep text in nodes concise.
- Use subgraphs for clearer groupings (e.g., `subgraph "Backend"`).
