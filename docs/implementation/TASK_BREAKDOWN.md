# Task Breakdown — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Task Format

Each task has:
- **ID**: Unique identifier (M0.x, R1.EX.y)
- **Title**: Concise description
- **Type**: `prototype`, `feature`, `infra`, `test`, `doc`
- **Priority**: `P0` (blocks milestone), `P1` (required), `P2` (nice-to-have)
- **Estimate**: Ideal days (1 engineer)
- **Dependencies**: Task IDs that must complete first
- **Milestone**: M0, R1-R6
- **Acceptance**: Verifiable completion criteria

---

## Phase 0: Foundation (Weeks 1-2) — SEQUENTIAL, REQUIRED

### F0: Monorepo & Core Infrastructure

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| F0.1 | Initialize monorepo with npm workspaces | infra | P0 | 1 | - | `npm install` works, workspaces configured |
| F0.2 | Configure TypeScript (strict, project refs) | infra | P0 | 1 | F0.1 | `tsc --noEmit` passes all packages |
| F0.3 | Set up Vite (renderer) + esbuild (main/preload) | infra | P0 | 2 | F0.1 | Dev server runs, HMR works |
| F0.4 | Electron security config (CSP, sandbox, context isolation) | infra | P0 | 2 | F0.3 | Window opens with security defaults |
| F0.5 | Create `@onepillar/domain` package (types, Zod schemas) | infra | P0 | 2 | F0.2 | Types compile, validation works |
| F0.6 | Create `@onepillar/design-tokens` package (build script) | infra | P0 | 1 | F0.2 | Tokens build to CSS vars + TS |
| F0.7 | Design token build pipeline (JSON → CSS vars + TS) | infra | P0 | 1 | F0.6 | `npm run build:tokens` works |
| F0.8 | Preload IPC contract definitions | infra | P0 | 2 | F0.5 | Typed `window.onePillar` API |
| F0.9 | CI/CD pipeline (typecheck, test, build) | infra | P0 | 2 | F0.1-F0.8 | GitHub Actions passes |

---

## Phase 1: Parallel Prototypes (Weeks 2-6) — PARALLEL WHERE SAFE

### WS-1: Canvas Performance Prototype (4 weeks)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS1.1 | React Flow setup with TypeScript + per-ID subscriptions | prototype | P0 | 3 | F0.3, F0.5 | App renders 100 nodes, per-ID hooks work |
| WS1.2 | Custom node types (sticky, shape, frame) with React.memo | prototype | P0 | 3 | WS1.1 | Nodes render, selectable, memoized |
| WS1.3 | Custom edge types (straight, elbow, curved) | prototype | P0 | 2 | WS1.1 | Edges connect, route correctly |
| WS1.4 | Viewport controls (pan, zoom, minimap, fit) | prototype | P0 | 2 | WS1.1 | Navigation smooth at 100 nodes |
| WS1.5 | LOD system integrated with React Flow zoom | prototype | P0 | 3 | WS1.1, WS1.4 | Node detail reduces at low zoom |
| WS1.6 | Spatial index (R-tree) in Main process, IPC query | prototype | P0 | 2 | F0.5, F0.8 | Viewport query <1ms |
| WS1.7 | Benchmark: Mount 5k nodes | test | P0 | 1 | WS1.1-WS1.5 | <2s |
| WS1.8 | Benchmark: Pan/zoom 1k & 5k | test | P0 | 2 | WS1.1-WS1.5 | ≥60fps@1k, ≥30fps@5k |
| WS1.9 | Benchmark: Drag single node at 5k | test | P0 | 1 | WS1.1-WS1.5 | <16ms/frame |
| WS1.10 | Benchmark: Memory 30min session | test | P0 | 1 | WS1.1-WS1.5 | <1GB RSS, no leak |
| WS1.11 | Document results + Go/No-go decision | doc | P0 | 1 | WS1.7-WS1.10 | Report with decision |

### WS-2: Arabic Editing Prototype (4 weeks)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS2.1 | Load bundled fonts (Noto Sans Arabic, Inter) via FontFace | prototype | P0 | 2 | F0.3 | Fonts available in renderer |
| WS2.2 | BiDi (bidi-shaper) + HarfBuzz (WASM) worker setup | prototype | P0 | 3 | WS2.1 | Worker ready, shapes text |
| WS2.3 | Implement shaped text cache (LRU, async) | prototype | P0 | 2 | WS2.2 | Cache hit <5ms, no race |
| WS2.4 | `detectDirection()` + direction-aware rendering | prototype | P0 | 1 | WS2.2 | Auto RTL/LTR detection |
| WS2.5 | Integrate with StickyNoteNode | prototype | P0 | 2 | WS2.3, WS1.2 | Arabic renders correctly |
| WS2.6 | Integrate with TextNode | prototype | P0 | 1 | WS2.3, WS1.2 | Arabic renders correctly |
| WS2.7 | Implement SVG export with embedded WOFF2 fonts | prototype | P0 | 3 | WS2.3 | SVG selectable, correct |
| WS2.8 | Implement PDF export (pdf-lib + harfbuzzjs glyph positioning) | prototype | P0 | 4 | WS2.3 | PDF selectable, correct |
| WS2.9 | Implement PNG export (Canvas 2D with shaped text) | prototype | P0 | 2 | WS2.3 | PNG pixel-perfect |
| WS2.10 | Run 27 Arabic test cases | test | P0 | 2 | WS2.5-WS2.9 | All pass |
| WS2.11 | Visual regression: PNG/SVG/PDF | test | P0 | 1 | WS2.7-WS2.9 | 0 pixel diff |
| WS2.12 | Document results | doc | P0 | 1 | WS2.10-WS2.11 | Report |

### WS-3: SQLite Autosave + Crash Recovery Prototype (4 weeks)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS3.1 | SQLite config (WAL, FULL, checkpoints) + minimal schema | prototype | P0 | 2 | F0.5 | Tables created, PRAGMAs set |
| WS3.2 | AutosaveWriter (Main) with correct debounce/maxAge timers | prototype | P0 | 3 | WS3.1 | Batch writer works, no ref errors |
| WS3.3 | IPC autosave:batch handler + Zod validation | prototype | P0 | 2 | WS3.2, F0.8 | Validated, typed, secure |
| WS3.4 | AutosaveClient (Renderer, debounce 500ms) | prototype | P0 | 2 | WS3.3 | Enqueues edits, flushes |
| WS3.5 | Benchmark: Autosave latency (burst edits) | test | P0 | 1 | WS3.2-WS3.4 | Avg <500ms, max <2s |
| WS3.6 | Benchmark: Write throughput | test | P0 | 1 | WS3.2 | >10k ops/sec |
| WS3.7 | Benchmark: Checkpoint performance | test | P0 | 1 | WS3.1 | 10MB <100ms |
| WS3.8 | Startup recovery sequence (WAL replay, log replay) | prototype | P0 | 3 | WS3.1, WS3.2 | Recovers uncommitted ops |
| WS3.9 | SnapshotService (auto + named, deduplicated) | prototype | P0 | 3 | WS3.1 | Snapshots created, verified |
| WS3.10 | Pre-migration backup (SQLite backup API, verified) | prototype | P0 | 2 | WS3.1 | Backup created, integrity ok |
| WS3.11 | Chaos test: Kill during rapid typing | test | P0 | 2 | WS3.8 | ≤2s loss, DB ok |
| WS3.12 | Chaos test: Kill during connector routing | test | P0 | 2 | WS3.8 | Connectors valid |
| WS3.13 | Chaos test: Power loss (fsync + kill) | test | P0 | 1 | WS3.8 | 0 loss |
| WS3.14 | Chaos test: Corruption → snapshot restore | test | P0 | 2 | WS3.9 | Restores from snapshot |
| WS3.15 | Chaos test: Concurrent boards | test | P0 | 1 | WS3.8 | All boards valid |
| WS3.16 | Document results | doc | P0 | 1 | WS3.5-WS3.15 | Report |

### WS-4: Export Rendering Prototype (4 weeks, starts Week 3)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS4.1 | Shared layout engine (computeExportLayout) | prototype | P0 | 3 | WS1.1, WS2.3 | Computes bounds, transforms, shapedText |
| WS4.2 | PNG exporter (Canvas 2D, multi-DPI, all object types) | prototype | P0 | 3 | WS4.1 | PNG at 72/150/300 DPI |
| WS4.3 | SVG exporter (embedded WOFF2, vector, selectable) | prototype | P0 | 3 | WS4.1, WS2.7 | SVG with fonts, selectable |
| WS4.4 | PDF exporter (pdf-lib + fontkit subsetting + harfbuzzjs) | prototype | P0 | 4 | WS4.1, WS2.8 | PDF selectable, font subsets |
| WS4.5 | Export all 10 object types | prototype | P0 | 3 | WS4.2-WS4.4 | All render correctly |
| WS4.6 | Visual regression: 24 test cases | test | P0 | 2 | WS4.2-WS4.4 | 0 pixel diff |
| WS4.7 | Benchmark: Export times | test | P0 | 1 | WS4.2-WS4.4 | <10s for 5k |
| WS4.8 | Arabic validation in all 3 exports | test | P0 | 2 | WS2.10, WS4.2-WS4.4 | 27 cases pass |
| WS4.9 | Document results | doc | P0 | 1 | WS4.6-WS4.8 | Report |

---

## Phase 2: Integration & Validation (Week 6-8)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| V1 | Cross-prototype integration tests (Canvas + Arabic + Export) | test | P0 | 3 | WS1-WS4 | All integrated, no regressions |
| V2 | Full chaos test suite execution | test | P0 | 2 | WS3.11-WS3.15 | All pass |
| V3 | Visual regression baseline capture (all prototypes) | test | P0 | 2 | WS1-WS4 | Baselines committed |
| V4 | Benchmark validation on target hardware | test | P0 | 2 | WS1.7-WS1.10, WS3.5-WS3.7, WS4.7 | All targets met |
| V5 | Go/No-go decision documentation | doc | P0 | 1 | V1-V4 | ADR updated if pivot needed |

---

## R1: Core Board (Weeks 9-20) - Summary

*Detailed breakdown deferred to milestone start - see MILESTONE_BREAKDOWN.md*

### M0.2: Arabic Editing Prototype

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| M0.2.1 | Load bundled fonts (Noto Sans Arabic, Inter) | prototype | P0 | 2 | - | Fonts available in renderer |
| M0.2.2 | Set up BiDi (bidi-shaper) + HarfBuzz (WASM) worker | prototype | P0 | 3 | M0.2.1 | Worker ready, shapes text |
| M0.2.3 | Implement shaped text cache (LRU) | prototype | P0 | 2 | M0.2.2 | Cache hit <5ms |
| M0.2.4 | Integrate with StickyNoteNode | prototype | P0 | 2 | M0.2.2 | Arabic renders correctly |
| M0.2.5 | Integrate with TextNode | prototype | P0 | 1 | M0.2.2 | Arabic renders correctly |
| M0.2.6 | Integrate with DocumentNode (Tiptap) | prototype | P1 | 3 | M0.2.2 | Arabic in editor |
| M0.2.7 | Implement SVG export with embedded fonts | prototype | P0 | 3 | M0.2.2 | SVG selectable, correct |
| M0.2.8 | Implement PDF export (pdf-lib + harfbuzzjs) | prototype | P0 | 4 | M0.2.2 | PDF selectable, correct |
| M0.2.9 | Implement PNG export (Canvas 2D) | prototype | P0 | 2 | M0.2.2 | PNG pixel-perfect |
| M0.2.10 | Run 27 Arabic test cases | test | P0 | 2 | M0.2.4-M0.2.9 | All pass |
| M0.2.11 | Visual regression: PNG/SVG/PDF | test | P0 | 1 | M0.2.7-M0.2.9 | 0 pixel diff |
| M0.2.12 | Document results | doc | P0 | 1 | M0.2.10-M0.2.11 | Report |

### M0.3: SQLite Autosave Prototype

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| M0.3.1 | Configure SQLite (WAL, FULL, checkpoints) | prototype | P0 | 1 | - | PRAGMAs set |
| M0.3.2 | Create minimal schema (boards, items, connectors, autosave_log) | prototype | P0 | 2 | M0.3.1 | Tables created |
| M0.3.3 | Implement AutosaveWriter (Main process) | prototype | P0 | 3 | M0.3.2 | Batch writer works |
| M0.3.4 | Implement IPC autosave:batch handler + Zod validation | prototype | P0 | 2 | M0.3.3 | Validated, typed |
| M0.3.5 | Implement AutosaveClient (Renderer, debounce 500ms) | prototype | P0 | 2 | M0.3.4 | Enqueues edits |
| M0.3.6 | Benchmark: Autosave latency (burst edits) | test | P0 | 1 | M0.3.3-M0.3.5 | Avg <500ms, max <2s |
| M0.3.7 | Benchmark: Write throughput | test | P0 | 1 | M0.3.3 | >10k ops/sec |
| M0.3.8 | Benchmark: Checkpoint performance | test | P0 | 1 | M0.3.1 | 10MB <100ms |
| M0.3.9 | Document results | doc | P0 | 1 | M0.3.6-M0.3.8 | Report |

### M0.4: Crash Recovery Prototype

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| M0.4.1 | Implement startup recovery sequence | prototype | P0 | 3 | M0.3.1 | Recovers WAL, replays log |
| M0.4.2 | Implement SnapshotService (auto + named) | prototype | P0 | 3 | M0.3.2 | Snapshots created |
| M0.4.3 | Implement pre-migration backup | prototype | P0 | 2 | M0.3.1 | Backup created, verified |
| M0.4.4 | Chaos test: Kill during rapid typing | test | P0 | 2 | M0.4.1 | ≤2s loss, DB ok |
| M0.4.5 | Chaos test: Kill during connector routing | test | P0 | 2 | M0.4.1 | Connectors valid |
| M0.4.6 | Chaos test: Power loss (sync + kill) | test | P0 | 1 | M0.4.1 | 0 loss |
| M0.4.7 | Chaos test: Corruption → snapshot restore | test | P0 | 2 | M0.4.1,M0.4.2 | Restores from snapshot |
| M0.4.8 | Chaos test: Concurrent boards | test | P0 | 1 | M0.4.1 | All boards valid |
| M0.4.9 | Document results | doc | P0 | 1 | M0.4.4-M0.4.8 | Report |

### M0.5: Export Rendering Prototype

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| M0.5.1 | Implement shared layout engine | prototype | P0 | 3 | M0.1.1 | Computes bounds, transforms |
| M0.5.2 | PNG exporter (Canvas 2D, multi-DPI) | prototype | P0 | 3 | M0.5.1 | PNG at 72/150/300 DPI |
| M0.5.3 | SVG exporter (embedded fonts, vector) | prototype | P0 | 3 | M0.5.1 | SVG with fonts |
| M0.5.4 | PDF exporter (pdf-lib + harfbuzzjs) | prototype | P0 | 4 | M0.5.1,M0.2.8 | PDF selectable |
| M0.5.5 | Export all 10 object types | prototype | P0 | 3 | M0.5.2-M0.5.4 | All render |
| M0.5.6 | Visual regression: 24 test cases | test | P0 | 2 | M0.5.2-M0.5.4 | 0 pixel diff |
| M0.5.6 | Benchmark: Export times | test | P0 | 1 | M0.5.2-M0.5.4 | <10s for 5k |
| M0.5.7 | Document results | doc | P0 | 1 | M0.5.6 | Report |

---

## R1: Core Board (Weeks 9-20)

### R1.E1: Project Setup (Weeks 9-10)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E1.1 | Initialize monorepo (npm workspaces) | infra | P0 | 1 | - | `npm install` works |
| R1.E1.2 | Configure TypeScript (strict, project refs) | infra | P0 | 1 | R1.E1.1 | `tsc` passes |
| R1.E1.3 | Set up Vite (renderer) + esbuild (main/preload) | infra | P0 | 2 | R1.E1.1 | Dev server runs |
| R1.E1.4 | Configure Electron (30.x, security defaults) | infra | P0 | 2 | R1.E1.1 | Window opens |
| R1.E1.5 | Set up CI/CD (GitHub Actions: typecheck, test, build) | infra | P0 | 2 | R1.E1.1 | Pipeline passes |
| R1.E1.6 | Configure ESLint, Prettier, Husky | infra | P1 | 1 | R1.E1.1 | Lint on commit |
| R1.E1.7 | Create design token build script | infra | P0 | 1 | - | Tokens → CSS vars + TS |
| R1.E1.8 | Set up Storybook (optional) | infra | P2 | 2 | R1.E1.1 | Components documented |

### R1.E2: Dashboard (Weeks 10-12)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E2.1 | Board list (grid + list view) | feature | P0 | 3 | R1.E1.3 | Boards display |
| R1.E2.2 | Folder tree (nested, drag-reorder) | feature | P0 | 3 | R1.E2.1 | Folders work |
| R1.E2.3 | Tag filtering + cloud | feature | P0 | 2 | R1.E2.1 | Tags filter |
| R1.E2.4 | Favorites toggle | feature | P0 | 1 | R1.E2.1 | Stars work |
| R1.E2.5 | Trash (30-day, restore, purge) | feature | P0 | 3 | R1.E2.1 | Trash works |
| R1.E2.6 | Board thumbnails (generate on save) | feature | P0 | 2 | R1.E2.1 | Thumbnails show |
| R1.E2.7 | Create/rename/duplicate/delete board | feature | P0 | 2 | R1.E2.1 | All CRUD works |
| R1.E2.8 | Template gallery (built-in) | feature | P1 | 2 | R1.E2.1 | Templates show |
| R1.E2.9 | Dashboard search (board titles) | feature | P1 | 2 | R1.E2.1 | Search works |

### R1.E3: Canvas Engine (Weeks 11-13)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E3.1 | React Flow integration + custom node/edge registries | feature | P0 | 3 | R1.E1.4 | Canvas renders |
| R1.E3.2 | Viewport: pan, zoom, fit, minimap, controls | feature | P0 | 3 | R1.E3.1 | Navigation works |
| R1.E3.3 | Grid + snap (configurable) | feature | P0 | 2 | R1.E3.1 | Grid snaps |
| R1.E3.4 | Background (dots/lines) | feature | P1 | 1 | R1.E3.1 | Background shows |
| R1.E3.5 | Selection overlay + marquee | feature | P0 | 2 | R1.E3.1 | Marquee selects |
| R1.E3.6 | Multi-select (Shift+Click, Ctrl+A) | feature | P0 | 2 | R1.E3.5 | Multi-select works |
| R1.E3.7 | Transform handles (resize, rotate) | feature | P0 | 2 | R1.E3.1 | Handles work |
| R1.E3.8 | Spatial index + LOD integration | feature | P0 | 2 | M0.1.4,M0.1.5 | Perf at 5k |
| R1.E3.8 | ToolController (V/H/N/S/T/P/L/F) | feature | P0 | 2 | R1.E3.1 | Tools switch |

### R1.E4: Basic Objects (Weeks 12-14)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E4.1 | StickyNoteNode (colors, auto-fit, Tab→new) | feature | P0 | 3 | R1.E3.1 | Sticky works |
| R1.E4.2 | ShapeNode (7 shapes, stroke/fill/style) | feature | P0 | 3 | R1.E3.1 | Shapes work |
| R1.E4.3 | TextNode (formatting, RTL) | feature | P0 | 2 | R1.E3.1,M0.2.5 | Text works |
| R1.E4.4 | FrameNode (title, order, navigation, nest) | feature | P0 | 3 | R1.E3.1 | Frames work |
| R1.E4.5 | ImageNode (lazy load, aspect) | feature | P0 | 2 | R1.E3.1 | Images work |
| R1.E4.6 | FreehandNode (perfect-freehand, pressure) | feature | P0 | 3 | R1.E3.1 | Pen works |
| R1.E4.7 | Color picker (8 presets + custom) | feature | P0 | 2 | R1.E4.1 | Colors work |
| R1.E4.8 | Context menu (per object type) | feature | P0 | 2 | R1.E4.1 | Menu shows |

### R1.E5: Connectors (Weeks 13-15)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E5.1 | Edge types: straight, elbow, curved | feature | P0 | 2 | R1.E3.1 | All 3 route |
| R1.E5.2 | Anchor system (9 presets + custom) | feature | P0 | 3 | R1.E4.1 | Anchors bind |
| R1.E5.3 | Arrowheads (5 styles, source/target) | feature | P0 | 2 | R1.E5.1 | Arrowheads show |
| R1.E5.4 | Connector labels (draggable, badge) | feature | P0 | 2 | R1.E5.1 | Labels work |
| R1.E5.5 | Line styles (solid, dashed, dotted, double) | feature | P0 | 1 | R1.E5.1 | Styles work |
| R1.E5.6 | Auto-route on move (incremental) | feature | P0 | 2 | R1.E5.1 | Updates live |
| R1.E5.7 | Waypoint editing (double-click) | feature | P1 | 2 | R1.E5.1 | Waypoints edit |
| R1.E5.8 | Connector context menu | feature | P0 | 1 | R1.E5.1 | Menu shows |

### R1.E6: Selection & Transform (Weeks 14-16)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E6.1 | Alignment (6: left/center/right, top/middle/bottom) | feature | P0 | 2 | R1.E3.7 | Align works |
| R1.E6.2 | Distribution (horizontal, vertical) | feature | P0 | 2 | R1.E6.1 | Distribute works |
| R1.E6.3 | Group/Ungroup (Ctrl+G/Shift+G) | feature | P0 | 2 | R1.E4.4 | Group works |
| R1.E6.4 | Lock/Unlock (context menu) | feature | P0 | 1 | R1.E4.1 | Lock works |
| R1.E6.5 | Z-order (bring/send, layers panel) | feature | P0 | 2 | R1.E3.7 | Z-order works |
| R1.E6.6 | Layers panel (tree, visibility, lock, rename) | feature | P0 | 3 | R1.E6.5 | Panel works |
| R1.E6.7 | Copy/Paste (intra/inter-board, OS clipboard) | feature | P0 | 3 | R1.E4.1 | Paste works |
| R1.E6.8 | Duplicate (Ctrl+D) | feature | P0 | 1 | R1.E6.7 | Duplicate works |

### R1.E7: Undo/Redo (Weeks 15-16)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E7.1 | Command pattern infrastructure | feature | P0 | 2 | R1.E3.1 | Commands work |
| R1.E7.2 | Commands for all mutations (move, resize, style, create, delete) | feature | P0 | 3 | R1.E7.1 | All ops undoable |
| R1.E7.3 | Micro-op grouping (drag=1, typing=debounced) | feature | P0 | 2 | R1.E7.1 | Semantic undo |
| R1.E7.4 | 200-step limit + memory management | feature | P0 | 1 | R1.E7.1 | Limit enforced |
| R1.E7.5 | Keyboard shortcuts (Ctrl+Z/Y, Ctrl+Shift+Z) | feature | P0 | 1 | R1.E7.1 | Shortcuts work |
| R1.E7.6 | History panel (optional) | feature | P2 | 2 | R1.E7.1 | Panel shows |

### R1.E8: Persistence (Weeks 16-17)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E8.1 | Full SQLite schema (boards, items, connectors, records, assets, snapshots, settings) | feature | P0 | 2 | M0.3.2 | Schema complete |
| R1.E8.2 | Migrations framework + pre-migration backup | feature | P0 | 2 | R1.E8.1 | Migrations run |
| R1.E8.3 | BoardService (CRUD, trash, duplicate, export/import) | feature | P0 | 3 | R1.E8.1 | Board ops work |
| R1.E8.4 | ItemService (create, update, move, group, lock, delete) | feature | P0 | 3 | R1.E8.1 | Item ops work |
| R1.E8.5 | ConnectorService (create, route, update, delete) | feature | P0 | 2 | R1.E8.1 | Connector ops work |
| R1.E8.6 | SnapshotService (auto, named, restore, purge) | feature | P0 | 3 | M0.4.2 | Snapshots work |
| R1.E8.7 | AssetService (ingest, dedupe, ref-count, GC) | feature | P0 | 2 | R1.E8.1 | Assets work |
| R1.E8.8 | SearchService (FTS5, Arabic tokenizer) | feature | P1 | 3 | R1.E8.1 | Search works |
| R1.E8.9 | AutosaveWriter integration (from M0) | feature | P0 | 1 | M0.3.3 | Autosave works |
| R1.E8.10 | SettingsService (app + user prefs) | feature | P0 | 2 | R1.E8.1 | Settings persist |

### R1.E9: Import/Export (Weeks 17-18)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E9.1 | .lboard format (manifest + assets ZIP) | feature | P0 | 3 | R1.E8.1,R1.E8.7 | Round-trip works |
| R1.E9.2 | .lboard import (streaming, validation, migration) | feature | P0 | 3 | R1.E9.1 | Import works |
| R1.E9.3 | PNG export (selection/frame/board, DPI, bg) | feature | P0 | 2 | M0.5.2 | PNG exports |
| R1.E9.4 | SVG export (selection/frame/board, fonts) | feature | P0 | 2 | M0.5.3 | SVG exports |
| R1.E9.5 | PDF export (selection/frame/board, fonts) | feature | P0 | 2 | M0.5.4 | PDF exports |
| R1.E9.6 | Export dialog (scope, format, options) | feature | P0 | 2 | R1.E9.3-R1.E9.5 | Dialog works |
| R1.E9.7 | Import dialog (.lboard, PDF, images, CSV) | feature | P0 | 2 | R1.E9.2 | Import works |

### R1.E10: Themes & Accessibility (Weeks 18-19)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E10.1 | Light/Dark/System theme (CSS vars) | feature | P0 | 2 | R1.E1.7 | Theme switches |
| R1.E10.2 | Density (compact/comfortable) | feature | P0 | 1 | R1.E10.1 | Density works |
| R1.E10.3 | Custom accent color | feature | P1 | 1 | R1.E10.1 | Accent works |
| R1.E10.4 | WCAG AA contrast (token validation) | feature | P0 | 1 | R1.E1.7 | All tokens pass |
| R1.E10.5 | Focus management (trap, restore, visible ring) | feature | P0 | 2 | R1.E3.1 | Focus works |
| R1.E10.6 | Keyboard shortcuts (all actions, configurable) | feature | P0 | 2 | R1.E7.5 | Shortcuts work |
| R1.E10.7 | Command palette (Ctrl+K, fuzzy search) | feature | P1 | 3 | R1.E10.6 | Palette works |
| R1.E10.8 | Reduced motion support | feature | P0 | 1 | R1.E10.1 | Animations off |
| R1.E10.9 | Screen reader labels (ARIA) | feature | P0 | 2 | R1.E3.1 | NVDA works |
| R1.E10.10 | axe-core CI integration | test | P0 | 1 | R1.E1.5 | 0 violations |

### R1.E11: Polish & R1 Gate (Weeks 19-20)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| R1.E11.1 | Offline test (network disabled, Wireshark) | test | P0 | 1 | All R1 | 0 outbound |
| R1.E11.2 | Crash test (kill during edit, verify ≤2s loss) | test | P0 | 1 | R1.E8.9 | Pass |
| R1.E11.3 | Portability test (export all types → import clean) | test | P0 | 2 | R1.E9.1-R1.E9.5 | Identical |
| R1.E11.4 | Connector stress test (move/resize/group) | test | P0 | 1 | R1.E5.1-R1.E5.6 | No detach |
| R1.E11.5 | Arabic test (mixed RTL/LTR in all objects + exports) | test | P0 | 2 | M0.2 | Pass |
| R1.E11.6 | Performance bench (60fps@1k, 30fps@5k, load<2s, mem<1GB) | test | P0 | 1 | R1.E3.8 | Pass |
| R1.E11.7 | Installer test (NSIS on clean Win10/11 VM) | test | P0 | 2 | R1.E1.4 | Installs, runs |
| R1.E11.8 | Bug fix sprint | feature | P0 | 3 | All above | 0 P0 bugs |

---

## R2-R5: Summary Tasks (Detailed breakdown deferred to milestone start)

### R2: Diagrams (Weeks 21-28) - ~40 tasks
- Diagram libraries (Flowchart, UML, ERD, BPMN) with search
- Advanced connectors (waypoints, obstacle avoidance)
- Mind maps (keyboard, collapse, auto-layout)
- Auto-layout (tree, layered via elkjs)
- Mermaid import (flowchart→native, others→image)
- Diagram polish

### R3: Planning (Weeks 29-36) - ~35 tasks
- Record model (fields, validation, dependencies)
- Kanban view (columns, drag-drop, WIP, swimlanes)
- Table view (TanStack Table, sort/filter/group, inline edit)
- Timeline view (scales, drag dates, dependencies, milestones)
- Shared records sync (PlanningStore, reactive views)
- CSV import/export

### R4: Study & Facilitation (Weeks 37-46) - ~50 tasks
- Rich text documents (Tiptap, blocks, slash commands, RTL)
- PDF import & annotation (PDF.js, overlay annotations)
- Links & comments (object/frame/board/URL, pins, threads)
- Presentation mode (frames→slides, nav, laser, notes)
- Templates (5 built-in, save custom, gallery)
- Facilitation (voting, timer, clustering)
- Search (FTS5, Arabic tokenizer, cross-board)

### R5: Prototyping (Weeks 47-52) - ~25 tasks
- Wireframe kit (low-fi shapes, style toggle)
- Clickable prototypes (hotspots, transitions, links)
- Local recording (screen+mic, WebM→MP4, playback)
- Prototype player

---

## Task Tracking Template

```markdown
## Task: R1.E3.1
**Title**: React Flow integration + custom node/edge registries
**Status**: 🔴 Not Started / 🟡 In Progress / 🟢 Done / ⚪ Blocked
**Assignee**: [Engineer]
**Started**: 2026-XX-XX
**Completed**: 2026-XX-XX
**Actual Hours**: X
**Notes**: 
- 
**Blockers**: 
- 
```