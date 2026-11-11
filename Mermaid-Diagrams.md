# Architecture Diagrams

All Wiki Mermaid diagrams are embedded directly inside Markdown code fences, so the separate GitHub Wiki can render them without external image files. Editable copies are in the code repository's `diagrams/` directory.

| Mermaid source | Purpose |
|---|---|
| `01-System-HLD.mmd` | Overall system architecture |
| `02-Runtime-Components.mmd` | CLI / notebook / LangGraph components |
| `03-Low-Level-Class-Design.mmd` | UML class/function/module relationships |
| `04-Conditional-Routing.mmd` | Routing branch design |
| `05-States-Reducers.mmd` | Per-field state merge semantics |
| `06-HR-IT-Wrapper-Subgraph.mmd` | Nested IT workflow with state translation |
| `07-HR-IT-Direct-Subgraph.mmd` | Nested IT workflow with shared schema |
| `08-Offline-CLI-Sequence.mmd` | Local request/execution sequence |
| `09-Optional-LLM-Sequence.mmd` | Hosted-model request sequence |
| `10-Security-Boundaries.mmd` | API and repository trust boundaries |

You can also export actual **per-demo compiled graph** Mermaid files after installing dependencies:

```powershell
python .\langgraph_example_multi_agents.py --export-mermaid .\generated-graphs
```

This creates `.mmd` files for the graph-building examples; the standalone `add_messages` example does not create a graph.
