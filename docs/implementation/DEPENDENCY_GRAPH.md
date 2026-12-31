# Dependency Graph — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Overview

This document maps all implementation dependencies across milestones, epics, and technical components. Used for sequencing, parallelization, and risk identification.

---

## Milestone Dependencies (Revised)

```
Phase 0: Foundation (Weeks 1-2) — SEQUENTIAL
├── F0.1: Monorepo + Workspaces
├── F0.2: TypeScript Config
├── F0.3: Vite + esbuild
├── F0.4: Electron Security
├── F0.5: @onepillar/domain (types, Zod)
├── F0.6: @onepillar/design-tokens
├── F0.7: Token Build Pipeline
├── F0.8: IPC Contracts
└── F0.9: CI/CD Pipeline
    │
    ▼
Phase 1: Parallel Prototypes (Weeks 2-6) — PARALLEL
├── WS-1: Canvas Performance ◄─── REQUIRES: F0.3, F0.5, F0.8
├── WS-2: Arabic Editing ◄─── REQUIRES: F0.3, F0.5
├── WS-3: SQLite Autosave + Crash Recovery ◄─── REQUIRES: F0.3, F0.5, F0.8
└── WS-4: Export Rendering ◄─── REQUIRES: WS-1, WS-2 (starts Week 3)
    │
    ▼
Phase 2: Integration & Validation (Weeks 6-8)
├── V1: Cross-prototype integration
├── V2: Full chaos suite
├── V3: Visual regression baselines
├── V4: Benchmark validation
└── V5: Go/No-go decision
    │
    ▼
M0 Gate Pass
    │
    ▼
R1 (Core Board) ◄─── REQUIRES: M0 Gate Pass
├── E1: Project Setup (uses Foundation)
├── E2: Dashboard
├── E3: Canvas Engine (uses WS-1)
├── E4: Basic Objects (uses WS-1, WS-2)
├── E5: Connectors (uses WS-1)
├── E6: Selection & Transform
├── E7: Undo/Redo
├── E8: Persistence (uses WS-3)
├── E9: Import/Export (uses WS-4)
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

## Phase 0: Foundation Dependencies (Sequential)

```
F0.1: Monorepo
    │
    ├──► F0.2: TypeScript Config
    │       │
    │       ├──► F0.3: Vite + esbuild
    │       │       │
    │       │       ├──► F0.4: Electron Security
    │       │       ├──► F0.5: @onepillar/domain
    │       │       │       │
    │       │       │       ├──► F0.8: IPC Contracts
    │       │       │       └──► F0.6: @onepillar/design-tokens
    │       │       │               │
    │       │       │               └──► F0.7: Token Build
    │       │       │
    │       │       └──► F0.9: CI/CD (needs all above)
    │       │
    │       └──► F0.6: @onepillar/design-tokens
    │               │
    │               └──► F0.7: Token Build
    │
    └──► F0.9: CI/CD (needs all packages)
```

---

## Phase 1: Parallel Workstream Dependencies

### WS-1: Canvas Performance

```
F0.3 (Vite) ──► WS1.1: React Flow + per-ID
    │
    ├──► WS1.2: Custom Nodes (memoized)
    ├──► WS1.3: Custom Edges
    ├──► WS1.4: Viewport Controls
    │       │
    │       ├──► WS1.5: LOD (uses zoom from WS1.4)
    │       └──► WS1.6: Spatial Index (Main process, IPC from F0.8)
    │
    ├──► WS1.7: Benchmark Mount
    ├──► WS1.8: Benchmark Pan/Zoom
    ├──► WS1.9: Benchmark Drag
    ├──► WS1.10: Benchmark Memory
    └──► WS1.11: Report + Decision
```

### WS-2: Arabic Editing

```
F0.3 (Vite) ──► WS2.1: Font Loading
    │
    ├──► WS2.2: BiDi + HarfBuzz Worker
    │       │
    │       ├──► WS2.3: Shaped Cache (async LRU)
    │       │       │
    │       │       ├──► WS2.4: detectDirection()
    │       │       ├──► WS2.5: StickyNoteNode (needs WS1.2)
    │       │       ├──► WS2.6: TextNode (needs WS1.2)
    │       │       ├──► WS2.7: SVG Export
    │       │       ├──► WS2.8: PDF Export
    │       │       └──► WS2.9: PNG Export
    │       │
    │       ├──► WS2.10: 27 Test Cases
    │       ├──► WS2.11: Visual Regression
    │       └──► WS2.12: Report
```

### WS-3: SQLite Autosave + Crash Recovery

```
F0.3 (Vite/esbuild) ──► WS3.1: SQLite Config + Schema
    │
    ├──► WS3.2: AutosaveWriter (Main process)
    │       │
    │       ├──► WS3.3: IPC Handler (needs F0.8)
    │       │       │
    │       │       ├──► WS3.4: AutosaveClient (Renderer)
    │       │       │       │
    │       │       │       ├──► WS3.5: Benchmark Latency
    │       │       │       ├──► WS3.6: Benchmark Throughput
    │       │       │       └──► WS3.7: Benchmark Checkpoint
    │       │       │
    │       │       └──► WS3.8: Startup Recovery
    │       │               │
    │       │               ├──► WS3.9: SnapshotService
    │       │               ├──► WS3.10: Pre-migration Backup
    │       │               ├──► WS3.11: Chaos: Rapid Typing
    │       │               ├──► WS3.12: Chaos: Connector Routing
    │       │               ├──► WS3.13: Chaos: Power Loss
    │       │               ├──► WS3.14: Chaos: Corruption
    │       │               └──► WS3.15: Chaos: Concurrent Boards
    │       │
    │       └──► WS3.16: Report
```

### WS-4: Export Rendering (Starts Week 3, needs WS-1 + WS-2)

```
WS1.1 (React Flow) + WS2.3 (Shaped Cache) ──► WS4.1: Layout Engine
    │
    ├──► WS4.2: PNG Exporter
    ├──► WS4.3: SVG Exporter (needs WS2.7)
    ├──► WS4.4: PDF Exporter (needs WS2.8)
    │       │
    │       ├──► WS4.5: All 10 Object Types
    │       ├──► WS4.6: Visual Regression (24 tests)
    │       ├──► WS4.7: Benchmark Export Times
    │       ├──► WS4.8: Arabic Validation (needs WS2.10)
    │       └──► WS4.9: Report
```

---

## Phase 2: Integration Dependencies

```
WS1 + WS2 + WS3 + WS4 ──► V1: Cross-prototype Integration
    │
    ├──► V2: Full Chaos Suite (needs WS3.11-WS3.15)
    ├──► V3: Visual Regression Baselines (needs WS1, WS2, WS4)
    ├──► V4: Benchmark Validation (needs WS1.7-WS1.10, WS3.5-WS3.7, WS4.7)
    └──► V5: Go/No-go Decision
        │
        └──► M0 Gate → R1
```

---

## Worktree Isolation Strategy

```bash
# Each workstream gets isolated worktree
git worktree add ../onepillar-foundation      main  # Phase 0
git worktree add ../onepillar-ws1-canvas      ws1/canvas
git worktree add ../onepillar-ws2-arabic      ws2/arabic
git worktree add ../onepillar-ws3-sqlite      ws3/sqlite
git worktree add ../onepillar-ws4-export      ws4/export
```

| Worktree | Branch | Packages Modified |
|---|---|---|
| foundation | `main` | All foundation packages |
| ws1-canvas | `ws1/canvas` | `@onepillar/canvas-proto`, `@onepillar/domain` |
| ws2-arabic | `ws2/arabic` | `@onepillar/arabic-proto`, `@onepillar/domain` |
| ws3-sqlite | `ws3/sqlite` | `@onepillar/autosave-proto`, `@onepillar/domain` |
| ws4-export | `ws4/export` | `@onepillar/export-proto`, `@onepillar/domain` |

**Merge Strategy**: Sequential PRs to `main` after each phase completes. Phase 1 workstreams merge independently after validation.

---

## Cross-Workstream Shared Dependencies

| Dependency | Provided By | Consumed By |
|---|---|---|
| `@onepillar/domain` types | F0.5 | All workstreams |
| Design tokens (CSS/TS) | F0.7 | All workstreams |
| IPC contracts | F0.8 | WS1, WS3, WS4 |
| Font files (WOFF2) | WS2.1 | WS2, WS4 |
| Spatial index IPC | WS1.6 | WS4 (layout) |
| Shaped text cache | WS2.3 | WS2, WS4 |
| Layout engine | WS4.1 | WS4 exporters |

---

## Critical Path (Updated)

```
F0.1 → F0.2 → F0.3 → F0.4 → F0.5 → F0.6 → F0.7 → F0.8 → F0.9  (Foundation: 10 days)
                                                         │
                                                         ▼
                    ┌─────────────────────────────────────┼─────────────────────────────────────┐
                    ▼                                     ▼                                     ▼
              WS1.1→WS1.5→WS1.8 (15 days)          WS2.1→WS2.3→WS2.8 (15 days)          WS3.1→WS3.4→WS3.8 (15 days)
                    │                                     │                                     │
                    └─────────────────────────────────────┼─────────────────────────────────────┘
                                                          ▼
                                                 WS4.1→WS4.4 (15 days, starts Day 15)
                                                          │
                                                          ▼
                                                  V1→V5 (10 days)
                                                          │
                                                          ▼
                                                      M0 Gate
```

**Total Critical Path**: ~50 days (10 weeks) — matches M0 timeline

---

## Parallelization Safety Matrix

| Pair | Safe? | Reason |
|---|---|---|
| WS-1 + WS-2 | ✅ | Different code paths (canvas vs text) |
| WS-1 + WS-3 | ✅ | Different processes (Renderer vs Main) |
| WS-2 + WS-3 | ✅ | No shared code |
| WS-1 + WS-4 | ⚠️ | WS-4 needs WS-1 layout → starts Week 3 |
| WS-2 + WS-4 | ⚠️ | WS-4 needs WS-2 shaped cache → starts Week 3 |
| WS-3 + WS-4 | ✅ | Different domains (persistence vs export) |

---

## Foundation Package Structure

```
onepillar/
├── package.json (workspaces root)
├── tsconfig.base.json
├── .github/workflows/
│   ├── ci.yml
│   └── release.yml
├── packages/
│   ├── domain/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── src/
│   │   │   ├── types/ (Board, Item, Connector, Record, ...)
│   │   │   ├── schemas/ (Zod validation)
│   │   │   └── index.ts
│   │   └── tests/
│   ├── design-tokens/
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── tokens/ (JSON source)
│   │   ├── scripts/build-tokens.ts
│   │   └── dist/ (CSS vars + TS types)
│   ├── canvas-proto/
│   ├── arabic-proto/
│   ├── autosave-proto/
│   ├── export-proto/
│   └── ui/ (future - R1+)
└── apps/
    └── desktop/
        ├── package.json
        ├── tsconfig.main.json
        ├── tsconfig.preload.json
        ├── tsconfig.renderer.json
        ├── src/
        │   ├── main/
        │   ├── preload/
        │   └── renderer/
        └── vite.config.ts
```

This structure ensures:
- `@onepillar/domain` is the single source of truth for types
- Design tokens build independently and are consumed by all
- Prototype packages are isolated and disposable
- Main app (`apps/desktop`) starts clean in R1 using validated foundation