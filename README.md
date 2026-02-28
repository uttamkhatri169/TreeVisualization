<div align="center">

```
╔══════════════════════════════════════════════════════╗
║           T A R G A R Y E N   L I N E A G E         ║
║               Dynasty Atlas  •  v2.0                 ║
╚══════════════════════════════════════════════════════╝
```

**An interactive royal family-tree explorer built on pure Python tree data structures.**  
Visualize the Targaryen dynasty through a sleek web UI *and* a vivid terminal print.

[![Python](https://img.shields.io/badge/Python-3.x-0ea5e9?style=flat-square&logo=python&logoColor=white)](https://python.org)
[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-a78bfa?style=flat-square&logo=html5&logoColor=white)](targaryen_lineage.html)
[![CSS3](https://img.shields.io/badge/CSS3-Glassmorphism-f472b6?style=flat-square&logo=css3&logoColor=white)](targaryen_lineage.html)
[![JS](https://img.shields.io/badge/JavaScript-Vanilla-fbbf24?style=flat-square&logo=javascript&logoColor=white)](targaryen_lineage.html)
[![License](https://img.shields.io/badge/License-MIT-6ee7b7?style=flat-square)](LICENSE)

</div>

---

## ◈ Overview

`Treevis` maps the **House Targaryen royal lineage** as a navigable tree data structure with two front-ends:

| Interface | What you get |
|-----------|-------------|
| 🌐 **Browser UI** | Neon-cyan dynasty chart with glass cards, aurora background, animated connectors, and an in-page query terminal |
| 🖥️ **Terminal** | ANSI-coloured tree with box-drawing connectors, crown/dragon icons, and lineage stats |

---

## ◈ Folder Map

```
17.Treevis/
├── got_visualizer.py         ← Python: Node/Tree classes + HTML generator
├── targaryen_lineage.html    ← Pre-built interactive browser visualization
└── README.md
```

---

## ◈ Quick Start

> **Requirement:** Python 3.x · any modern browser

```bash
# Run everything at once
python got_visualizer.py
```

The script will:
1. Print the tree to the terminal with ANSI colours  
2. Display dynasty statistics  
3. Write `targaryen_lineage.html` and open it in your browser  

**Already have the HTML?** Open it directly:

```bash
open targaryen_lineage.html        # macOS
start targaryen_lineage.html       # Windows
xdg-open targaryen_lineage.html    # Linux
```

---

## ◈ Web UI — Feature Breakdown

```
┌─────────────────────────────────────────────────────────┐
│  HEADER          brand · member count · generations      │
├──────────────────────────────────┬──────────────────────┤
│                                  │  ⚡ QUERY TERMINAL   │
│      Dynasty Tree (SVG-like)     │  ─────────────────── │
│                                  │  quick-command btns  │
│   ◆ FOUNDER  ─── ◇ MEMBER        │  scrollable output   │
│         │                        │  > ancestors Rhaenyra│
│    ┌────┴────┐                   │  ─────────────────── │
│  ◇ Node   ◇ Node                 │  [ type command ] RUN│
│                                  │                      │
├──────────────────────────────────┴──────────────────────┤
│  FOOTER    House Targaryen · TREE DATA STRUCTURES        │
└─────────────────────────────────────────────────────────┘
```

| Capability | Detail |
|------------|--------|
| **Aurora background** | Animated gradient that shifts hue continuously |
| **Grid overlay** | Subtle tech-grid for depth perception |
| **Glassmorphic cards** | Backdrop-blur nodes with gradient borders |
| **Gold founder chip** | Root node gets a distinct gold glow treatment |
| **Selection pulse** | Rose-red pulsing highlight on clicked node |
| **Sibling connector bars** | Horizontal gradient line links siblings |
| **Query terminal** | Full command parser embedded in sidebar |
| **Auto-context on click** | Clicking a node auto-prints ancestors & children |
| **Responsive layout** | Stacks vertically below 860 px |

---

## ◈ Terminal Commands

```
> help                         list all commands
> parent   <name>              get direct parent
> children <name>              list direct children
> ancestors <name>             trace path up to root
> descendants <name>           DFS all descendants
> path <name>                  root → node chain
> check <child> <ancestor>     lineage membership check
> select <name>                highlight node in tree
> print                        text-render full tree
> stats                        members / gens / founder
> clear                        wipe terminal output
```

**Example session:**

```
> ancestors Daemon Blackfyre
  Ancestors: Aegon IV → Viserys II → Aegon III → Jacaerys → Rhaenyra → Viserys I …

> check Aemond Viserys I
  ✓ Aemond IS a descendant of Viserys I

> path Aegon IV
  Path: Aegon I → Aenys I → Jaehaerys I → Baelon → Viserys I → … → Aegon IV
```

---

## ◈ Architecture

```
got_visualizer.py
│
├── class Node
│    ├── name, title, house, reign
│    ├── children[]  ·  parent ref
│    └── to_dict()
│
├── class Tree
│    ├── add(parent, child)
│    ├── parent_of()       ancestors_of()
│    ├── children_of()     descendants_of()
│    ├── path_to_root()    is_descendant()
│    ├── depth_of()        height()
│    ├── size()            to_json()
│    └── print_tree()  ← ANSI terminal output
│
└── generate_html_visualization()
     └── inlines tree JSON → targaryen_lineage.html
```

---

## ◈ Data-Structure Concepts Demonstrated

| Concept | Where |
|---------|-------|
| **N-ary tree insertion** | `Tree.add()` |
| **BFS / DFS traversal** | `descendants_of()`, `print_tree()` |
| **Ancestor path tracing** | `ancestors_of()`, `path_to_root()` |
| **Lineage membership** | `is_descendant()` — O(depth) |
| **Tree height & depth** | `height()`, `depth_of()` |
| **Serialization** | `to_json()` → embedded in HTML |
| **Parent back-pointer** | `Node.parent` for O(1) upward traversal |

---

## ◈ Tech Stack

| Layer | Choice | Why |
|-------|--------|-----|
| Core logic | Python 3.x | Clean OOP tree implementation |
| Web UI | HTML5 + CSS3 + Vanilla JS | Zero dependencies, runs offline |
| Typography | Orbitron + Inter (Google Fonts) | Sci-fi / modern contrast |
| Animations | CSS keyframes + `requestAnimationFrame` | Smooth without a framework |
| Terminal colours | ANSI escape codes | Universal Python support |

---

<div align="center">

*Fire and Blood — mapped as a tree.*  
🐉

</div>
