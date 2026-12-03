# Diagrams (Mermaid color plan)

Every Mermaid diagram in the README and docs is colored by what the thing is, so the same kind of box has the same color everywhere. Light fill, darker border, always dark text (`#1f2937`), so it reads on GitHub's light and dark themes. Do not invent new colors; pick the closest role. Keep diagrams small.

| Role | Fill | Border | Used for |
| --- | --- | --- | --- |
| `people` | `#dbeafe` | `#2563eb` | People, browsers, phones, clients; steps that ask the user something |
| `hardware` | `#dcfce7` | `#16a34a` | Raspberry Pi, the LCD display |
| `code` | `#ffedd5` | `#ea580c` | Our code: Worker, API, pages, face runtime; deploy steps |
| `storage` | `#ede9fe` | `#7c3aed` | D1, R2, database and storage steps |
| `outside` | `#fce7f3` | `#db2777` | Services we do not run: Recurse |
| `check` | `#fef9c3` | `#ca8a04` | Checks and decisions |
| `stop` | `#fee2e2` | `#dc2626` | Stop or error |
| `neutral` | `#f3f4f6` | `#6b7280` | Untrusted code (the sandboxed face) or anything else |

How to apply it:
- **Flowcharts:** put a `classDef` line for each role used, then a `class ID1,ID2 role` line. Same line for every role, only the name and colors change:
  `classDef code fill:#ffedd5,stroke:#ea580c,color:#1f2937,stroke-width:2px`
  `class API,PAGE code`
- **Sequence diagrams:** wrap each participant in `box rgb(r,g,b) Title` ... `end`, using the fill color as RGB (for example storage is `rgb(237,233,254)`). Add this first line so the participant boxes stay neutral: `%%{init: {'theme': 'base', 'themeVariables': {'actorBkg': '#ffffff', 'actorBorder': '#6b7280', 'actorTextColor': '#1f2937', 'actorLineColor': '#9ca3af', 'signalColor': '#374151', 'noteBkgColor': '#fef9c3', 'noteBorderColor': '#ca8a04', 'noteTextColor': '#1f2937'}}}%%`
- **ER diagrams:** the tables are storage, so use the purple `%%{init ...}%%` line at the top of the diagram in `docs/design.md` (copy it). Do not use `classDef` in ER diagrams; GitHub may not support it.
- After changing a diagram, render it (`npm run docs`) and look at it before committing.
