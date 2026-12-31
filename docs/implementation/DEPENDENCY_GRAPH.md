# Dependency Graph — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Overview

This document maps all implementation dependencies across milestones, epics, and technical components. Used for sequencing, parallelization, and risk identification.

---

## Milestone Dependencies

```
M0 (Technical Validation)
├── Canvas Performance Prototype
├── Arabic Editing Prototype
├── SQLite Autosave Prototype
├── Crash Recovery Prototype
└── Export Rendering Prototype
    │
    ▼
R1 (Core Board) ◄─── REQUIRES: M0 Gate Pass
├── E1: Project Setup (Electron, React, Vite, TS, CI)
├── E2: Dashboard
├── E3: Canvas Engine
├── E4: Basic Objects
├── E5: Connectors
├── E6: Selection & Transform
├── E7: Undo/Redo
├── E8: Persistence
├── E9: Import/Export
└── E10: Themes & A11y
    │
    ▼
R2 (Diagrams) ◄─── REQUIRES: R1 Canvas Engine, Connectors, Objects
├── E1: Diagram Libraries
├── E2: Advanced Connectors
├── E3: Mind Maps
├── E4: Auto-Layout
├── E5: Mermaid Import
└── E6: Diagram Polish
    │
    ▼
R3 (Planning) ◄─── REQUIRES: R1 Persistence, Canvas, Objects
├── E1: Record Model
├── E2: Kanban View
├── E3: Table View
├── E4: Timeline View
├── E5: Shared Records Sync
└── E6: CSV Import/Export
    │
    ▼
R4 (Study & Facilitation) ◄─── REQUIRES: R1 Canvas, Objects, Export, R3 Records
├── E1: Rich Text Documents
├── E2: PDF Import & Annotation
├── E3: Links & Comments
├── E4: Presentation Mode
├── E5: Templates
├── E6: Facilitation
└── E7: Search
    │
    ▼
R5 (Prototyping) ◄─── REQUIRES: R1 Canvas, R2 Mind Maps, R4 Presentation
├── E1: Wireframe Kit
├── E2: Clickable Prototypes
├── E3: Local Recording
├── E4: Prototype Player
    │
    ▼
R6 (Local AI) ◄─── OPTIONAL, REQUIRES: R5, R4 Documents
├── E1: Ollama Integration
├── E2: Generate
├── E3: Cluster
├── E4: Summarize
```

---

## Epic-Level Dependencies (R1)

```
E1: Project Setup
    │
    ├──► E2: Dashboard (needs build system, types)
    ├──► E3: Canvas Engine (needs React, xyflow)
    ├──► E8: Persistence (needs Electron, better-sqlite3)
    └──► E10: Themes (needs CSS-in-JS, design tokens)

E2: Dashboard
    │
    ├──► E8: Persistence (board CRUD)
    └──► E9: Import/Export (board-level)

E3: Canvas Engine
    │
    ├──► E4: Basic Objects (node types)
    ├──► E5: Connectors (edge types)
    ├──► E6: Selection (viewport, interaction)
    └──► E7: Undo/Redo (command manager)

E4: Basic Objects
    │
    ├──► E5: Connectors (anchors on objects)
    ├──► E6: Selection (selectable objects)
    ├──► E7: Undo/Redo (object commands)
    └──► E8: Persistence (item schema)

E5: Connectors
    │
    ├──► E6: Selection (selectable edges)
    ├──► E7: Undo/Redo (connector commands)
    └──► E8: Persistence (connector schema)

E6: Selection & Transform
    │
    ├──► E7: Undo/Redo (transform commands)
    └──► E8: Persistence (position updates)

E7: Undo/Redo
    │
    └──► E8: Persistence (command serialization)

E8: Persistence
    │
    ├──► E2: Dashboard (board list)
    ├──► E9: Import/Export (.lboard)
    └──► E10: Themes (settings storage)

E9: Import/Export
    │
    ├──► E8: Persistence (full board serialization)
    └──► E3: Canvas Engine (layout computation)

E10: Themes & A11y
    │
    ├──► E2: Dashboard (theme toggle)
    ├──► E3: Canvas Engine (canvas theme)
    └──► E8: Persistence (theme settings)
```

---

## Component-Level Dependencies

### Core Packages

```
@onepillar/domain
    │
    ├──► @onepillar/application (uses entities, repositories)
    ├──► @onepillar/infrastructure (implements repositories)
    └──► apps/desktop (uses types, validation)

@onepillar/application
    │
    ├──► @onepillar/domain
    ├──► @onepillar/infrastructure (uses DB, assets)
    └──► apps/desktop (IPC handlers)

@onepillar/infrastructure
    │
    ├──► @onepillar/domain (implements repositories)
    ├──► better-sqlite3
    ├──► fs/promises
    └──► electron (Main process only)

@onepillar/ui
    │
    ├──► @onepillar/design-tokens (tokens)
    ├──► react, react-dom
    ├──► styled-components / CSS-in-JS
    └──► phosphor-icons

@onepillar/design-tokens
    │
    ├──► JSON token files
    └──► build script → CSS vars + TS types

apps/desktop (Main)
    │
    ├──► @onepillar/application (services)
    ├──► @onepillar/infrastructure (DB, assets)
    ├──► electron (BrowserWindow, IPC)
    └──► electron-builder (packaging)

apps/desktop (Renderer)
    │
    ├──► @onepillar/ui (components)
    ├──► @onepillar/application (IPC client)
    ├──► @xyflow/react (canvas)
    ├──► perfect-freehand (inking)
    ├──► @tiptap/core (rich text)
    ├──► pdfjs-dist (PDF viewing)
    ├──► elkjs (layout)
    ├──► mermaid (diagram import)
    ├──► bidi-shaper + harfbuzzjs (Arabic)
    ├──► pdf-lib (PDF export)
    └──► zod (validation)
```

### Feature Component Dependencies

#### Canvas Engine (`apps/desktop/src/features/canvas`)

```
CanvasViewport
    │
    ├──► ReactFlowInstance (xyflow)
    ├──► NodeRegistry (custom nodes)
    ├──► EdgeRegistry (custom edges)
    ├──► SelectionManager
    ├──► ToolController
    ├──► CommandManager
    ├──► SpatialIndex (R-tree)
    ├──► LODRenderer
    └──► Minimap, ZoomControls, Background

NodeRegistry
    │
    ├──► StickyNoteNode
    ├──► ShapeNode
    ├──► TextNode
    ├──► FrameNode
    ├──► ImageNode
    ├──► PdfNode
    ├──► DocumentNode (TiptapEditor)
    ├──► FreehandNode (perfect-freehand)
    └──► MindMapNode (elkjs)

EdgeRegistry
    │
    ├──► StraightEdge
    ├──► ElbowEdge
    └──► CurvedEdge
```

#### Planning System (`apps/desktop/src/features/planning`)

```
PlanningStore (Single Source)
    │
    ├──► KanbanView (@dnd-kit)
    ├──► TableView (TanStack Table)
    └──► TimelineView (SVG Gantt)

RecordSyncEngine
    │
    ├──► Derives Kanban columns from status
    ├──► Derives Table rows from records
    └──► Derives Timeline bars from dates
```

#### Document System (`apps/desktop/src/features/documents`)

```
TiptapEditor
    │
    ├──► Custom Extensions (Arabic, RTL, blocks)
    ├──► SlashCommandMenu
    ├──► Collaboration (excluded)
    └──► Export (HTML, Markdown)

PdfViewer
    │
    ├──► PDF.js (page rendering)
    ├──► AnnotationLayer (overlay)
    └──► TextLayer (search)

PdfExporter (pdf-lib)
    │
    ├──► FontSubsetter (fontkit)
    ├──► GlyphPositioner (harfbuzzjs)
    └──► LayoutEngine (shared)
```

---

## Data Flow Dependencies

```
User Input (Renderer)
    │
    ▼
ToolController / SelectionManager / Editor
    │
    ▼
CommandManager (creates Command)
    │
    ▼
Command.execute() → Optimistic UI Update
    │
    ▼
AutosaveClient.enqueue() → IPC: autosave:batch
    │
    ▼
Main Process: AutosaveWriter.enqueue()
    │
    ▼
Writer Queue → SQLite Transaction (WAL)
    │
    ▼
DB Commit → Response { version, timestamp }
    │
    ▼
Renderer: Update "Saved" indicator
    │
    ▼
Main: Broadcast board:changed event
    │
    ▼
Other Windows: Sync UI
```

---

## Critical Path (Longest Dependency Chain)

```
M0 Prototypes (8 weeks)
    │
    ▼
R1 E1: Project Setup (2 weeks)
    │
    ▼
R1 E3: Canvas Engine (3 weeks) ──► React Flow integration, custom nodes
    │
    ▼
R1 E4: Basic Objects (2 weeks) ──► Sticky, Shape, Text, Frame nodes
    │
    ▼
R1 E5: Connectors (2 weeks) ──► Edge types, routing, anchors
    │
    ▼
R1 E6: Selection & Transform (2 weeks) ──► Multi-select, transform, align
    │
    ▼
R1 E8: Persistence (2 weeks) ──► SQLite schema, autosave, snapshots
    │
    ▼
R1 E9: Import/Export (2 weeks) ──► .lboard, PNG, SVG, PDF
    │
    ▼
R1 Gate (2 weeks)
    │
    ▼
R2 E1: Diagram Libraries (2 weeks)
    │
    ▼
R2 E3: Mind Maps (2 weeks)
    │
    ▼
R2 E4: Auto-Layout (2 weeks)
    │
    ▼
R3 E5: Shared Records Sync (2 weeks) ──► CRITICAL: Single source for 3 views
    │
    ▼
R4 E2: PDF Import & Annotation (3 weeks) ──► PDF.js + annotations
    │
    ▼
R4 E4: Presentation Mode (2 weeks)
    │
    ▼
R5 E3: Local Recording (2 weeks)

Total Critical Path: ~38 weeks (excluding M0)
```

---

## Parallelization Opportunities

### Within R1 (After Canvas Engine)

```
E4: Basic Objects (2w)     ┐
E5: Connectors (2w)        ├─ Can run in parallel (different node/edge types)
E6: Selection (2w)         ┘
    │
    ▼
E7: Undo/Redo (2w)         ┐
E8: Persistence (2w)       ├─ Can run in parallel
E10: Themes & A11y (2w)    ┘
    │
    ▼
E9: Import/Export (2w)     (depends on E8, E3)
```

### Across Milestones

```
R2 E1: Diagram Libraries ──► Can start once R1 E4+E5 done (week 16)
R2 E3: Mind Maps ──► Can start once R1 E4+E5 done (week 16)
R3 E1: Record Model ──► Can start once R1 E8 done (week 19)
```

---

## External Dependencies

| Dependency | Version | Purpose | Risk |
|---|---|---|---|
| Electron | 30.x | App shell | Low (stable) |
| React | 18.3 | UI framework | Low |
| @xyflow/react | 12.1 | Canvas engine | Medium (perf) |
| perfect-freehand | 1.2 | Inking | Low |
| @tiptap/core | 2.4 | Rich text | Medium (RTL) |
| pdfjs-dist | 4.5 | PDF viewing | Medium (BiDi bugs) |
| elkjs | 0.9 | Auto-layout | Low |
| mermaid | 10.9 | Diagram import | Low |
| bidi-shaper | latest | BiDi algorithm | Low |
| harfbuzzjs | latest | Arabic shaping | Medium (WASM) |
| pdf-lib | 1.17 | PDF generation | Medium (complex) |
| better-sqlite3 | 9.4 | Database | Low |
| zod | 3.23 | Validation | Low |

---

## Dependency Risk Matrix

| Dependency | If Delayed | Mitigation |
|---|---|---|
| React Flow perf | M0 fails | Pivot to custom Canvas 2D |
| harfbuzzjs WASM | Arabic shaping fails | Fallback to Canvas `direction` CSS |
| pdfjs-dist BiDi | PDF import text broken | Overlay annotations only |
| pdf-lib + harfbuzzjs | PDF export Arabic fails | Rasterize text in PDF |
| elkjs | Auto-layout fails | Defer to R3, manual layout only |
| better-sqlite3 native | Build fails on Windows | Prebuild binaries, CI cache |

---

## Build Order (Monorepo)

```json
{
  "workspaces": [
    "packages/*",
    "apps/desktop"
  ],
  "scripts": {
    "build:tokens": "tsx scripts/build-tokens.ts",
    "build:domain": "tsc -p packages/domain/tsconfig.json",
    "build:application": "tsc -p packages/application/tsconfig.json",
    "build:infrastructure": "tsc -p packages/infrastructure/tsconfig.json",
    "build:ui": "tsc -p packages/ui/tsconfig.json && vite build -c packages/ui/vite.config.ts",
    "build:desktop:main": "tsc -p apps/desktop/tsconfig.main.json",
    "build:desktop:preload": "tsc -p apps/desktop/tsconfig.preload.json",
    "build:desktop:renderer": "vite build -c apps/desktop/vite.config.ts",
    "build": "npm run build:tokens && npm run build:domain && npm run build:application && npm run build:infrastructure && npm run build:ui && npm run build:desktop:main && npm run build:desktop:preload && npm run build:desktop:renderer"
  }
}
```

---

## CI/CD Dependency Checks

```yaml
# .github/workflows/ci.yml
jobs:
  typecheck:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build:tokens
      - run: npm run build:domain
      - run: npm run build:application
      - run: npm run build:infrastructure
      - run: npm run build:ui
      - run: npm run build:desktop:main
      - run: npm run build:desktop:preload
      - run: npm run build:desktop:renderer

  test:
    needs: typecheck
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run test:unit
      - run: npm run test:integration

  benchmark:
    needs: test
    runs-on: windows-latest
    if: github.event_name == 'schedule' || github.event_name == 'workflow_dispatch'
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run build
      - run: npm run bench:canvas
      - run: npm run bench:autosave
      - run: npm run bench:export

  package:
    needs: test
    runs-on: windows-latest
    if: github.event_name == 'release'
    steps:
      - uses: actions/checkout@v4
      - run: npm ci
      - run: npm run package
      - uses: actions/upload-artifact@v4
        with:
          name: installer
          path: dist/installer/*.exe
```