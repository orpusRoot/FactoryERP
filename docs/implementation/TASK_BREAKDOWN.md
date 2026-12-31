# Task Breakdown — OnePillar

Version: 1.1
Date: 2026-12-31

---

## Task Format

Each task has:
- **ID**: Unique identifier (F0.x, WS1.x, Vx)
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
| F0.1 | Initialize monorepo with npm workspaces | infra | P0 | 1 | - | `npm install` works, workspaces configured, root package.json with workspaces array |
| F0.2 | Configure TypeScript (strict, project refs) | infra | P0 | 1 | F0.1 | `tsc --noEmit` passes all packages, tsconfig.base.json with project references |
| F0.3 | Set up Vite (renderer) + esbuild (main/preload) | infra | P0 | 2 | F0.1 | Dev server runs, HMR works, main/preload bundle without errors |
| F0.4 | Electron security config (CSP, sandbox, context isolation) | infra | P0 | 2 | F0.3 | Window opens with `contextIsolation: true`, `sandbox: true`, CSP headers |
| F0.5 | Create `@onepillar/domain` package (types, Zod schemas) | infra | P0 | 2 | F0.2 | Types compile, Zod validation works for Board, Item, Connector, Record |
| F0.6 | Create `@onepillar/design-tokens` package (build script) | infra | P0 | 1 | F0.2 | Tokens build to CSS vars + TS types, `npm run build:tokens` works |
| F0.7 | Design token build pipeline (JSON → CSS vars + TS) | infra | P0 | 1 | F0.6 | Output: `dist/tokens.css`, `dist/tokens.d.ts`, consumed by packages |
| F0.8 | Preload IPC contract definitions (`contextBridge`) | infra | P0 | 2 | F0.5 | Typed `window.onePillar` API exposed, Zod-validated handlers in main |
| F0.9 | CI/CD pipeline (typecheck, test, build) | infra | P0 | 2 | F0.1-F0.8 | GitHub Actions passes: typecheck, unit tests, build artifacts |

---

## Phase 1: Parallel Prototypes (Weeks 2-6) — PARALLEL WHERE SAFE

### WS-1: Canvas Performance Prototype (4 weeks)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS1.1 | React Flow setup with TypeScript + per-ID subscriptions (`useNode`, `useNodesData`) | prototype | P0 | 3 | F0.3, F0.5 | App renders 100 nodes, per-ID hooks work (re-render only on data change) |
| WS1.2 | Custom node types (sticky, shape, frame) with `React.memo` | prototype | P0 | 3 | WS1.1 | Nodes render, selectable, memoized (no re-render on unrelated changes) |
| WS1.3 | Custom edge types (straight, elbow, curved) | prototype | P0 | 2 | WS1.1 | Edges connect, route correctly, arrowheads visible |
| WS1.4 | Viewport controls (pan, zoom, minimap, fit) | prototype | P0 | 2 | WS1.1 | Navigation smooth at 100 nodes, zoom 0.05-4.0 |
| WS1.5 | LOD system integrated with React Flow zoom (component swap) | prototype | P0 | 3 | WS1.1, WS1.4 | Node detail reduces at low zoom (<0.25), component swap works |
| WS1.6 | Spatial index (R-tree) in Main process, IPC query | prototype | P0 | 2 | F0.5, F0.8 | Viewport query <1ms, returns visible node IDs |
| WS1.7 | Benchmark: Mount 5k nodes | test | P0 | 1 | WS1.1-WS1.5 | <2s cold start (measured via `performance.now()`) |
| WS1.8 | Benchmark: Pan/zoom 1k & 5k | test | P0 | 2 | WS1.1-WS1.5 | ≥60fps@1k, ≥30fps@5k (100 frame avg, `performance.measureUserTiming`) |
| WS1.9 | Benchmark: Drag single node at 5k | test | P0 | 1 | WS1.1-WS1.5 | <16ms/frame p95 (drag 100px) |
| WS1.10 | Benchmark: Memory 30min session | test | P0 | 1 | WS1.1-WS1.5 | <1GB RSS, no leak trend (slope <1MB/min, `process.memoryUsage()` in Main) |
| WS1.11 | Document results + Go/No-go decision | doc | P0 | 1 | WS1.7-WS1.10 | Report with decision, ADR if pivot needed |

### WS-2: Arabic Editing Prototype (4 weeks)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS2.1 | Load bundled fonts (Noto Sans Arabic, Inter) via FontFace API | prototype | P0 | 2 | F0.3 | Fonts available in renderer, `document.fonts.ready` resolves |
| WS2.2 | BiDi (bidi-shaper) + HarfBuzz (WASM) worker setup | prototype | P0 | 3 | WS2.1 | Worker ready, shapes text, returns `ShapedRun[]` with glyphs/advances |
| WS2.3 | Implement shaped text cache (async LRU, Promise-based) | prototype | P0 | 2 | WS2.2 | Cache hit <5ms, no race condition (Map<string, Promise<>>) |
| WS2.4 | Direction detection using `bidi-shaper.detectDirection()` (UAX #9) | prototype | P0 | 1 | WS2.2 | Returns 'ltr'|'rtl'|'neutral', tested on 27 test cases |
| WS2.5 | Integrate with StickyNoteNode (uses WS1.2) | prototype | P0 | 2 | WS2.3, WS1.2 | Arabic renders correctly, mixed RTL/LTR works |
| WS2.6 | Integrate with TextNode (uses WS1.2) | prototype | P0 | 1 | WS2.3, WS1.2 | Arabic renders correctly, cursor logical |
| WS2.7 | Implement SVG export with embedded WOFF2 fonts | prototype | P0 | 3 | WS2.3 | SVG selectable, correct, fonts embedded base64 |
| WS2.8 | Implement PDF export (pdf-lib drawText + harfbuzzjs positioning) | prototype | P0 | 4 | WS2.3 | PDF selectable, correct; test both manual positioning and raster fallback |
| WS2.9 | Implement PNG export (Canvas 2D with shaped text) | prototype | P0 | 2 | WS2.3 | PNG pixel-perfect vs canvas |
| WS2.10 | Run 27 Arabic test cases | test | P0 | 2 | WS2.5-WS2.9 | All pass (see test matrix in ARABIC_EDITING_PROTOTYPE.md) |
| WS2.11 | Visual regression: PNG/SVG/PDF | test | P0 | 1 | WS2.7-WS2.9 | 0 pixel diff (threshold 0.1%) |
| WS2.12 | Document results | doc | P0 | 1 | WS2.10-WS2.11 | Report with test matrix, performance numbers |

### WS-3: SQLite Autosave + Crash Recovery Prototype (4 weeks)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS3.1 | SQLite config (WAL, FULL, checkpoints) + minimal schema | prototype | P0 | 2 | F0.5 | Tables created, PRAGMAs set, `integrity_check` = ok |
| WS3.2 | AutosaveWriter (Main) with correct debounce/maxAge timers (declared before use) | prototype | P0 | 3 | WS3.1 | Batch writer works, no ref errors, single writer pattern |
| WS3.3 | IPC autosave:batch handler + Zod validation | prototype | P0 | 2 | WS3.2, F0.8 | Validated, typed, secure, `contextBridge` exposed |
| WS3.4 | AutosaveClient (Renderer, debounce 500ms) | prototype | P0 | 2 | WS3.3 | Enqueues edits, flushes, re-queues on failure |
| WS3.5 | Benchmark: Autosave latency (burst edits) | test | P0 | 1 | WS3.2-WS3.4 | Avg <500ms, max <2000ms (200 burst edits) |
| WS3.6 | Benchmark: Write throughput | test | P0 | 1 | WS3.2 | >10k ops/sec (1000 ops in transaction) |
| WS3.7 | Benchmark: Checkpoint performance | test | P0 | 1 | WS3.1 | 10MB WAL <100ms |
| WS3.8 | Startup recovery sequence (WAL replay, log replay) | prototype | P0 | 3 | WS3.1, WS3.2 | Recovers uncommitted ops, DB integrity ok |
| WS3.9 | SnapshotService (auto + named, deduplicated) | prototype | P0 | 3 | WS3.1 | Snapshots created, verified, deduplicated by hash |
| WS3.10 | Pre-migration backup (SQLite backup API, verified) | prototype | P0 | 2 | WS3.1 | Backup created, `integrity_check` = ok |
| WS3.11 | Chaos test: Kill during rapid typing (process crash) | test | P0 | 2 | WS3.8 | ≤2s data loss, DB ok |
| WS3.12 | Chaos test: Kill during connector routing | test | P0 | 2 | WS3.8 | Connectors valid, all source/target exist |
| WS3.13 | Chaos test: Power loss (fsync + kill) | test | P0 | 1 | WS3.8 | 0 loss (FileHandle.fsync before kill) |
| WS3.14 | Chaos test: Corruption → snapshot restore | test | P0 | 2 | WS3.9 | Restores from snapshot, data ≥ snapshot point |
| WS3.15 | Chaos test: Concurrent boards | test | P0 | 1 | WS3.8 | All boards valid, no cross-contamination |
| WS3.16 | Document results | doc | P0 | 1 | WS3.5-WS3.15 | Report with latency dist, recovery times, integrity checks |

### WS-4: Export Rendering Prototype (4 weeks, starts Week 3)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| WS4.1 | Shared layout engine (computeExportLayout) | prototype | P0 | 3 | WS1.1, WS2.3 | Computes bounds, transforms, shapedText from WS-2 cache |
| WS4.2 | PNG exporter (Canvas 2D, multi-DPI, all object types) | prototype | P0 | 3 | WS4.1 | PNG at 72/150/300 DPI, all 10 object types render |
| WS4.3 | SVG exporter (embedded WOFF2, vector, selectable) | prototype | P0 | 3 | WS4.1, WS2.7 | SVG with fonts, selectable, all 10 object types |
| WS4.4 | PDF exporter (pdf-lib + fontkit subsetting + harfbuzzjs) | prototype | P0 | 4 | WS4.1, WS2.8 | PDF selectable, font subsets, Arabic via manual positioning OR raster fallback |
| WS4.5 | Export all 10 object types | prototype | P0 | 3 | WS4.2-WS4.4 | All render correctly (sticky, shape, text, frame, image, PDF, document, freehand, connector, mindmap) |
| WS4.6 | Visual regression: 24 test cases | test | P0 | 2 | WS4.2-WS4.4 | 0 pixel diff (threshold 0.1%), deterministic viewport |
| WS4.7 | Benchmark: Export times | test | P0 | 1 | WS4.2-WS4.4 | <10s for 5k (PNG), <5s (SVG), <15s (PDF) |
| WS4.8 | Arabic validation in all 3 exports | test | P0 | 2 | WS2.10, WS4.2-WS4.4 | 27 cases pass in PNG/SVG/PDF |
| WS4.9 | Document results | doc | P0 | 1 | WS4.6-WS4.8 | Report with screenshots, perf table, known issues |

---

## Phase 2: Integration & Validation (Week 6-8)

| ID | Title | Type | Priority | Est. | Deps | Acceptance |
|---|---|---|---|---|---|---|
| V1 | Cross-prototype integration tests (Canvas + Arabic + Export) | test | P0 | 3 | WS1-WS4 | All integrated, no regressions, Arabic in canvas exports |
| V2 | Full chaos test suite execution | test | P0 | 2 | WS3.11-WS3.15 | All 8 scenarios pass, ≤2s loss, DB integrity ok |
| V3 | Visual regression baseline capture (all prototypes) | test | P0 | 2 | WS1-WS4 | Baselines committed to git, deterministic seeds |
| V4 | Benchmark validation on target hardware | test | P0 | 2 | WS1.7-WS1.10, WS3.5-WS3.7, WS4.7 | All targets met on specified hardware |
| V5 | Go/No-go decision documentation | doc | P0 | 1 | V1-V4 | ADR updated if pivot needed, signed by PO/Eng |

---

## R1: Core Board (Weeks 9-20) - Summary

*Detailed breakdown deferred to milestone start - see MILESTONE_BREAKDOWN.md*

---

## Open Unresolved Technical Questions (Tracked)

| ID | Question | Impact | Workstream | Decision By |
|---|---|---|---|---|
| U1 | PDF Arabic fallback: manual glyph positioning vs rasterized PNG | High | WS-2, WS-4 | Week 3 |
| U2 | Spatial index: Main process vs Renderer Worker | Medium | WS-1 | Week 3 |
| U3 | Visual regression tool: pixelmatch vs playwright | Low | WS-4 | Week 4 |
| U4 | Benchmark hardware: exact CPU/GPU spec | Medium | All | Week 1 |
| U5 | Font subsetting: per-export vs shared subset cache | Low | WS-4 | Week 3 |

---

## Decisions Requiring Product Owner Approval

| ID | Decision | Options | Recommendation |
|---|---|---|---|
| D1 | Minimum Windows version for M0 benchmarks | Win10 1903+ / Win11 only | Win10 1903+ |
| D2 | PDF Arabic quality vs performance tradeoff | Perfect glyph positioning (slow) / Raster fallback (fast) | Prototype both, decide by data |
| D3 | Visual regression threshold | 0% / 0.1% / 0.5% pixel diff | 0.1% |
| D4 | M0 timeline extension if prototypes fail | Extend 2 weeks / Pivot immediately | Pivot immediately (ADR) |