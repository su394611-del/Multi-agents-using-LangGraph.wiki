# Repository Layout

```text
Multi-Agents-LangGraph/
├── README.md
├── langgraph_example_multi_agents.py
├── langgraph_exmaple_multi_agents.ipynb
├── requirements_langgraph_example.txt
├── run_windows.cmd
├── .gitignore
├── .env.example
├── wiki/
│   ├── Home.md
│   ├── System-Architecture.md
│   ├── Low-Level-Design.md
│   ├── _Sidebar.md
│   └── ... other Wiki pages
├── diagrams/
│   ├── 01-System-HLD.mmd
│   ├── 03-Low-Level-Class-Design.mmd
│   └── ... other Mermaid sources
├── scripts/
│   ├── publish-wiki.ps1
│   └── publish-wiki.cmd
└── docs/
    ├── PUBLISHING.md
    └── CHANGES_FROM_UPLOAD.md
```

The original five filenames are all present at the top level. `wiki/` is included in the **code-repository ZIP for convenience**, but GitHub Wiki pages render only after you publish these Markdown files to the separate `.wiki.git` repository. The publishing script does this safely.
