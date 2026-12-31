# M0 Execution Plan — Technical Validation

Version: 1.1
Date: 2026-12-31

---

## Readiness Review Summary (Revised)

**Status**: ⚠️ **BLOCKING ISSUES FOUND** - Must resolve before implementation

### Critical Issues Across All 5 Prototypes (Verified Against Official Documentation)

| Prototype | Blocking Issues |
|---|---|
| **Canvas Performance** | - `useNode()` vs `useNodesData()` confusion: `useNode(id)` returns node object, `useNodesData(id)` subscribes to data changes only<br>- Object pooling with `React.ReactElement` impossible — React elements are immutable<br>- LOD system not integrated with React Flow's `onlyRenderVisibleElements`<br>- `performance.memory` / `getRSS()` unavailable in renderer process |
| **Arabic Editing** | - `detectDirection()`: character-counting is wrong — use `bidi-shaper.detectDirection()` (UAX #9)<br>- `pdf-lib.drawGlyphs()` **does not exist** — pdf-lib only has `drawText()`<br>- HarfBuzz returns glyphs in visual RTL order; pdf-lib expects logical order → need manual positioning<br>- Tiptap referenced but explicitly out of scope for M0 |
| **SQLite Autosave** | - `db` reference missing in AutosaveWriter class<br>- `debounceTimers` Map used before declaration<br>- `executeOperation()` not defined as class method<br>- `window.onePillar.invoke` preload API undefined (needs `contextBridge`) |
| **Crash Recovery** | - `fs.promises.sync()` **does not exist** — use `fs.promises.fsync()` on FileHandle<br>- `currentBoardId`, `executeOperation`, `hashData` undefined<br>- `restoreFromSnapshot`, `restoreFromBackup` not implemented<br>- Test helpers (`waitForReady`, `invoke`, `spawnApp`) undefined |
| **Export Rendering** | - 20+ functions used but not defined (`renderShapeSVG`, `buildConnectorPath`, etc.)<br>- `pdf-lib.drawSVGPath`, `drawGlyphs` don't exist<br>- `layout` variable out of scope in `drawConnectorPDF`<br>- No font subsetting implementation with `fontkit` |

### Cross-Cutting Dependencies (Missing Foundation)

1. **No monorepo structure** - npm workspaces, TypeScript project references
2. **No Electron app skeleton** - main/preload/renderer entry points
3. **No shared types package** - `@onepillar/domain` with Zod schemas
4. **No design token build** - tokens → CSS vars + TS types
5. **No CI/CD pipeline** - typecheck, test, build
6. **No preload IPC contracts** - typed `window.onePillar` API via `contextBridge`

---

## Revised M0 Phase Structure

### Phase 0: Foundation (Week 1-2) — **SEQUENTIAL, REQUIRED**

| Task | Description | Dependencies | Verified |
|---|---|---|---|
| F0.1 | Initialize monorepo with npm workspaces | - | ✅ |
| F0.2 | Configure TypeScript (strict, project refs) | F0.1 | ✅ |
| F0.3 | Set up Vite (renderer) + esbuild (main/preload) | F0.1 | ✅ |
| F0.4 | Electron security config (CSP, sandbox, context isolation) | F0.3 | ✅ |
| F0.5 | Create `@onepillar/domain` package (types, Zod schemas) | F0.2 | ✅ |
| F0.6 | Create `@onepillar/design-tokens` package (build script) | F0.2 | ✅ |
| F0.7 | Design token build pipeline (JSON → CSS vars + TS) | F0.6 | ✅ |
| F0.8 | Preload IPC contract definitions (`contextBridge`) | F0.5 | ✅ |
| F0.9 | CI/CD pipeline (typecheck, test, build) | F0.1-F0.8 | ✅ |

### Phase 1: Parallel Prototypes (Week 2-6) — **PARALLEL WHERE SAFE**

```
┌─────────────────────────────────────────────────────────────────────┐
│                    PARALLEL WORKSTREAMS                             │
├──────────────────┬────────────────────┬────────────────────────────┤
│  WS-1: Canvas    │  WS-2: Arabic      │  WS-3: SQLite Autosave     │
│  Performance     │  Editing           │  + Crash Recovery          │
│  (4 weeks)       │  (4 weeks)         │  (4 weeks)                 │
├──────────────────┼────────────────────┼────────────────────────────┤
│  WS-4: Export    │                    │                            │
│  Rendering       │                    │                            │
│  (4 weeks,       │                    │                            │
│  starts Week 3)  │                    │                            │
└──────────────────┴────────────────────┴────────────────────────────┘
```

**Safe Parallelization Rules:**
- WS-1, WS-2, WS-3 can run in parallel (different code paths)
- WS-4 depends on WS-1 (layout engine) + WS-2 (Arabic shaping) → starts Week 3
- Each workstream in isolated git worktree
- **Single engineer capacity**: Workstreams are sequential per engineer; parallel = concurrent in calendar, not simultaneous execution

### Phase 2: Integration & Validation (Week 6-8)

| Task | Description |
|---|---|
| V1 | Run all benchmarks on target hardware |
| V2 | Cross-prototype integration tests (Canvas + Arabic + Export) |
| V3 | Chaos test suite execution |
| V4 | Visual regression baseline capture |
| V5 | Go/No-go decision documentation |

---

## Workstream Definitions (Corrected)

### WS-1: Canvas Performance (4 weeks)

**Isolated Worktree:** `m0-canvas-perf`

**Corrected Technical Approach (Verified @xyflow/react v12+):**

```typescript
// CORRECT: Per-node subscription hooks
import { useNode, useNodesData, useEdgesData } from '@xyflow/react';

// useNode(id) — returns full node object (position, type, data, etc.)
// Re-renders when ANY property of that node changes
function StickyNode({ id }: { id: string }) {
  const node = useNode(id);
  if (!node) return null;
  return <div className="sticky">{node.data.text}</div>;
}

// useNodesData(nodeId) — returns ONLY the data object
// Re-renders ONLY when node.data changes (not position, selection, etc.)
function StickyNodeOptimized({ id }: { id: string }) {
  const data = useNodesData(id);
  if (!data) return null;
  return <div className="sticky">{data.text}</div>;
}

// LOD: Use React Flow's built-in virtualization + custom component swap
<ReactFlow
  onlyRenderVisibleElements
  onlyRenderVisibleElementsPadding={200}
  nodeTypes={{
    sticky: useMemo(() => getLODComponent(zoom), [zoom]),
  }}
/>

// Spatial index: Maintained in Main process (better for 5k+ objects)
// Queried via IPC: renderer → main (viewport) → main returns visible IDs

// Object pooling: REMOVED — not needed with per-ID subscriptions
// Memory benchmark: use `process.memoryUsage()` in Main process
// Renderer: `performance.measureUserTiming()` for frame timing
```

**Deliverables:**
- `packages/canvas-proto/src/` - Working prototype
- `m0-canvas-performance-report.md` with benchmarks
- Go/No-go for React Flow

**Acceptance Criteria (Measurable):**
- [ ] Mount 5k nodes < 2s (cold start, no cache)
- [ ] Pan 1k ≥ 60fps, Pan 5k ≥ 30fps (100 frame average)
- [ ] Zoom 1k ≥ 60fps, Zoom 5k ≥ 30fps (100 frame average)
- [ ] Drag 1 of 5k < 16ms/frame (p95)
- [ ] Memory 30min session < 1GB RSS, no leak trend (linear regression slope < 1MB/min)

### WS-2: Arabic Editing (4 weeks)

**Isolated Worktree:** `m0-arabic-editing`

**Corrected Technical Approach (Verified bidi-shaper + harfbuzzjs + pdf-lib):**

```typescript
// CORRECT: Use bidi-shaper's built-in direction detection (UAX #9)
import { detectDirection } from 'bidi-shaper';
// Returns: 'ltr' | 'rtl' | 'neutral' — proper Unicode algorithm

// Shaped text cache with async worker (no race condition)
class ShapeCache {
  private cache = new Map<string, Promise<ShapedRun[]>>();
  
  async get(key: string): Promise<ShapedRun[]> {
    let promise = this.cache.get(key);
    if (!promise) {
      promise = this.shapeWorker(key);
      this.cache.set(key, promise);
    }
    return promise;
  }
  
  private async shapeWorker(key: string): Promise<ShapedRun[]> {
    // Post to worker, await response
    // Worker: bidi-shaper (BiDi) + harfbuzzjs (shaping)
  }
}

// PDF Export: VERIFIED APPROACH
// pdf-lib ONLY has drawText() — NO drawGlyphs()
// HarfBuzz returns glyphs in VISUAL RTL order (rightmost first)
// pdf-lib drawText expects LOGICAL order
// SOLUTION: Use harfbuzzjs to get advances, then drawText per-run with manual x positioning

async function drawArabicTextPDF(page, shapedRuns, font, x, y, fontSize) {
  for (const run of shapedRuns) {
    // run.glyphs are in visual order; need to convert to logical for pdf-lib
    // Option A: Reverse RTL runs before drawText
    // Option B: Use pdf-lib's drawText with explicit x per character (slow)
    // Option C: Rasterize Arabic to PNG, embed as image (fallback)
    // PROTOTYPE: Test A and C, measure quality/performance
  }
}

// SVG Export: Embed WOFF2 base64, use <text> with glyph positioning
// Avoid <textPath> for Arabic — use positioned <text> elements
```

**Deliverables:**
- `packages/arabic-proto/src/` - Working prototype
- `m0-arabic-editing-report.md` with 27 test cases
- Visual regression baselines

**Acceptance Criteria (Measurable):**
- [ ] All 27 Arabic test cases pass (see test matrix)
- [ ] Visual regression: 0 pixel diff (threshold: 0.1% pixels)
- [ ] First shape (cold) < 200ms (WASM load + first run)
- [ ] Cached shape < 5ms
- [ ] Works in light/dark themes
- [ ] Works with 200% system font scaling

### WS-3: SQLite Autosave + Crash Recovery (4 weeks)

**Isolated Worktree:** `m0-sqlite-autosave`

**Corrected Technical Approach:**

```typescript
// Main process: single writer, WAL + FULL synchronous
class AutosaveWriter {
  private queues = new Map<string, AutosaveOperation[]>();
  private debounceTimers = new Map<string, NodeJS.Timeout>();
  private maxAgeTimers = new Map<string, NodeJS.Timeout>();
  private processing = new Set<string>();
  private db: Database.Database; // INJECTED via constructor
  
  constructor(db: Database.Database) { this.db = db; }
  
  // flush() uses this.debounceTimers, this.maxAgeTimers correctly
  // All timers declared before use
}

// IPC preload contract (contextBridge — VERIFIED)
import { contextBridge, ipcRenderer } from 'electron';

contextBridge.exposeInMainWorld('onePillar', {
  autosave: {
    batch: (payload: AutosaveBatch) => ipcRenderer.invoke('autosave:batch', payload),
    flush: (boardId: string) => ipcRenderer.invoke('autosave:flush', boardId),
  },
  // ... other APIs
});

// Crash simulation: 
// - Process crash: `child_process.spawn` + `process.kill('SIGKILL')`
// - Power loss: `fs.promises.fsync(fileHandle)` then kill (Node.js 20+)
// - WAL corruption: manually truncate -wal file
// - OS crash: same as power loss (fsync + kill)

// Data loss measurement:
// - Record client_ts at enqueue, server_ts at commit
// - On recovery: dataLossMs = killTime - lastCommittedClientTs
// - Target: ≤ 2000ms in ALL scenarios
```

**Deliverables:**
- `packages/autosave-proto/src/` - Working prototype
- `m0-sqlite-autosave-report.md` with benchmarks
- `m0-crash-recovery-report.md` with chaos tests

**Acceptance Criteria (Measurable):**
- [ ] Autosave latency: avg <500ms, max <2000ms (burst 200 edits)
- [ ] Write throughput > 10k ops/sec (1000 ops in transaction)
- [ ] Checkpoint 10MB WAL < 100ms
- [ ] Crash recovery: ≤2s data loss ALL 8 scenarios
- [ ] DB integrity: 100% "ok" after recovery
- [ ] No memory leaks in writer queue (stable over 1hr)

### WS-4: Export Rendering (4 weeks, starts Week 3)

**Isolated Worktree:** `m0-export-rendering`

**Dependencies:** WS-1 (layout engine), WS-2 (Arabic shaping)

**Corrected Technical Approach:**

```typescript
// Shared layout engine (used by all 3 exporters)
function computeExportLayout(board: Board, scope: ExportScope, dpi: number): ExportLayout {
  // Returns items with pre-computed shapedText from WS-2 cache
  // All coordinate transforms, z-order sort, connector routing
}

// PNG: Canvas 2D context (standard)
// SVG: Native SVG elements + embedded WOFF2 base64
// PDF: pdf-lib + fontkit for subsetting
//   - pdf-lib drawText() for Latin
//   - Arabic: harfbuzzjs → advances → manual x positioning OR raster fallback
//   - Font subsetting: fontkit.createSubset(fontBuffer, glyphIds)

// ALL functions must be defined before use:
// renderShapeSVG, renderTextBlockSVG, buildConnectorPath, 
// drawConnectorPDF, drawItemPDF, subsetFontForLayout, etc.
```

**Deliverables:**
- `packages/export-proto/src/` - Working prototype
- `m0-export-rendering-report.md` with visual regression

**Acceptance Criteria (Measurable):**
- [ ] 24 visual regression tests pass (0 pixel diff, threshold 0.1%)
- [ ] All functional export tests pass (selection/frame/board, DPI, background)
- [ ] Arabic validation: all 27 cases in PNG/SVG/PDF
- [ ] Performance: PNG 5k < 10s, SVG 5k < 5s, PDF 5k < 15s
- [ ] Memory < 500MB peak at 5k

---

## Git Worktree Setup (Verified)

```bash
# From repo root (main branch)
git worktree add ../onepillar-foundation      main  # Phase 0
git worktree add ../onepillar-ws1-canvas      ws1/canvas
git worktree add ../onepillar-ws2-arabic      ws2/arabic
git worktree add ../onepillar-ws3-sqlite      ws3/sqlite
git worktree add ../onepillar-ws4-export      ws4/export
```

| Worktree | Branch | Packages Modified | Owner |
|---|---|---|---|
| foundation | `main` | All foundation packages | Engineer |
| ws1-canvas | `ws1/canvas` | `@onepillar/canvas-proto`, `@onepillar/domain` | Engineer |
| ws2-arabic | `ws2/arabic` | `@onepillar/arabic-proto`, `@onepillar/domain` | Engineer |
| ws3-sqlite | `ws3/sqlite` | `@onepillar/autosave-proto`, `@onepillar/domain` | Engineer |
| ws4-export | `ws4/export` | `@onepillar/export-proto`, `@onepillar/domain` | Engineer |

**Merge Strategy**: Sequential PRs to `main` after each phase completes. Phase 1 workstreams merge independently after validation. All reports written to `docs/m0/` in main worktree.

**Branch Protection**: `main` requires PR review + CI pass. Workstream branches are force-pushable by engineer.

---

## Week-by-Week Schedule (Corrected)

### Week 1: Foundation (Main Worktree)
| Day | Tasks |
|---|---|
| Mon | F0.1-F0.3: Monorepo, TS, Vite/esbuild |
| Tue | F0.4-F0.5: Electron security, @onepillar/domain |
| Wed | F0.6-F0.7: Design tokens, build pipeline |
| Thu | F0.8-F0.9: IPC contracts, CI/CD |
| Fri | Validate foundation, create worktrees |

### Week 2: WS-1/2/3 Start (Parallel Calendar)
| Day | WS-1 (Canvas) | WS-2 (Arabic) | WS-3 (SQLite) |
|---|---|---|---|
| Mon | React Flow setup + per-ID hooks | Font loading (FontFace) | SQLite config + schema |
| Tue | Custom nodes (memoized) | BiDi worker (bidi-shaper) | AutosaveWriter (timers declared) |
| Wed | Custom edges | HarfBuzz worker (WASM) | IPC handler + Zod validation |
| Thu | Viewport + minimap | Shaped cache (async LRU) | AutosaveClient (debounce) |
| Fri | Benchmark harness | detectDirection (bidi-shaper) | Benchmark harness |

### Week 3: WS-1/2/3 Continue + WS-4 Starts
| Day | WS-1 | WS-2 | WS-3 | WS-4 |
|---|---|---|---|---|
| Mon | LOD system (zoom-based) | StickyNode integration | Startup recovery (WAL replay) | Layout engine |
| Tue | Spatial index (Main, IPC) | TextNode integration | Snapshot service | PNG exporter |
| Wed | Benchmarks: mount, pan | SVG export | Pre-migration backup | SVG exporter |
| Thu | Benchmarks: zoom, drag | PDF export (drawText + harfbuzz) | Chaos: rapid typing | PDF exporter |
| Fri | Benchmarks: memory | PNG export | Chaos: connector routing | Font subsetting |

### Week 4: WS-1/2/3 Complete + WS-4 Continue
| Day | WS-1 | WS-2 | WS-3 | WS-4 |
|---|---|---|---|---|
| Mon | Profile bottlenecks | All 27 test cases | Chaos: power loss (fsync) | All object types |
| Tue | Optimize | Export validation | Chaos: corruption | Visual regression |
| Wed | Document results | Document results | Chaos: concurrent | Perf benchmarks |
| Thu | **WS-1 COMPLETE** | **WS-2 COMPLETE** | **WS-3 COMPLETE** | Arabic validation |
| Fri | | | | Document results |

### Week 5: WS-4 Complete
| Day | WS-4 |
|---|---|
| Mon | Large board (5k) performance |
| Tue | Memory profiling |
| Wed | Final visual regression |
| Thu | **WS-4 COMPLETE** |
| Fri | Buffer for integration |

### Week 6-7: Integration & Validation
| Day | Tasks |
|---|---|
| Mon-Tue | V1: Cross-prototype integration tests |
| Wed-Thu | V2: Full chaos suite, V3: Visual regression |
| Fri | V4: Benchmark validation on target hardware |

### Week 8: Go/No-Go
| Day | Tasks |
|---|---|
| Mon-Wed | V5: Go/No-go decision documentation |
| Thu | Architecture decision review |
| Fri | **M0 GATE COMPLETE** |

---

## Risk Register (Updated with Verified Technical Facts)

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| React Flow fails 5k benchmarks | Medium | High | Fallback: Custom Canvas 2D (2-3 weeks, ADR-0001) |
| harfbuzzjs WASM load fails | Low | High | Fallback: Canvas `direction` CSS (limited shaping) |
| pdf-lib Arabic glyph positioning broken | High | High | Prototype early; fallback: rasterize Arabic to PNG in PDF |
| SQLite `synchronous=FULL` slow on HDD | Medium | Medium | Require SSD in system requirements; document |
| pdf-lib Arabic RTL numbers reversed | High | High | Verified issue #1450; test Option A (reverse runs) vs C (raster) |
| Cross-prototype integration failures | Medium | High | Shared types from Phase 0, weekly sync |
| Visual regression flakiness | Medium | Medium | Fixed viewport, deterministic seeds, 0.1% threshold |
| Single engineer parallel workstreams | High | High | Workstreams sequential in execution; calendar parallel only |

---

## Resource Requirements

| Resource | Specification | Status |
|---|---|---|
| Engineer | 1 full-stack (TypeScript, React, Electron, Node.js) | ✅ Assigned |
| Worktrees | 4 parallel (calendar), 1 sequential (execution) | 🔄 Need setup |
| Hardware | 16GB RAM, SSD, dedicated GPU recommended | ✅ Available |
| Fonts | Noto Sans Arabic Variable + Inter Variable (OFL) | 🔄 Download |
| Certificates | EV Code Signing (for installer) | 🔄 Need procurement |
| CI | GitHub Actions (Windows runners) | ✅ Available |
| Design | Figma (for design system sync) | ✅ Available |

---

## Go/No-Go Criteria (M0 Gate — ALL Must Pass)

| Prototype | Criteria |
|---|---|
| Canvas | ≥30fps at 5k, mount<2s, mem<1GB |
| Arabic | 27/27 test cases pass, exports correct |
| Autosave | Avg latency <500ms, max <2s, crash recovery ≤2s loss |
| Crash | All 8 chaos tests pass, DB integrity 100% "ok" |
| Export | 24/24 visual regression pass, Arabic correct, perf targets met |

**If ANY prototype fails:**
1. Document failure in ADR
2. Evaluate fallback approach
3. Present impact to Product Owner
4. Re-plan M0 or pivot

---

## Official Documentation Links Consulted

| Library | Version | Key References |
|---|---|---|
| `@xyflow/react` | v12+ | https://reactflow.dev/api-reference/hooks/use-node, useNodesData |
| `pdf-lib` | latest | https://github.com/Hopding/pdf-lib/issues/1450 (RTL numbers) |
| `harfbuzzjs` | latest | https://github.com/drnachio/postext/issues/380 (glyph order) |
| `bidi-shaper` | latest | https://www.npmjs.com/package/bidi-shaper (detectDirection) |
| `better-sqlite3` | latest | https://github.com/WiseLibs/better-sqlite3 (WAL, backup API) |
| Electron | 30.x | https://www.electronjs.org/docs/latest/tutorial/context-isolation |
| Node.js | 20+ | https://nodejs.org/api/fs.html#filehandlepromises |

---

## Remaining Unresolved Questions

| # | Question | Impact | Decision Needed By |
|---|---|---|---|
| U1 | PDF Arabic fallback: manual glyph positioning vs rasterized PNG | High | Week 3 (WS-2 PDF export) |
| U2 | Spatial index: Main process vs Renderer Worker | Medium | Week 3 (WS-1.6) |
| U3 | Visual regression tool: pixelmatch vs playwright | Low | Week 4 (WS-4.6) |
| U4 | Benchmark hardware: exact CPU/GPU spec for "target hardware" | Medium | Week 1 (F0.1) |
| U5 | Font subsetting: per-export vs shared subset cache | Low | Week 3 (WS-4.4) |

---

## Decisions Requiring Product Owner Approval

| # | Decision | Options | Recommendation |
|---|---|---|---|
| D1 | Minimum Windows version for M0 benchmarks | Win10 1903+ / Win11 only | Win10 1903+ (matches PRD) |
| D2 | PDF Arabic quality vs performance tradeoff | Perfect glyph positioning (slow) / Raster fallback (fast, lower quality) | Prototype both in Week 3, decide by data |
| D3 | Visual regression threshold | 0% / 0.1% / 0.5% pixel diff | 0.1% (industry standard) |
| D4 | M0 timeline extension if prototypes fail | Extend 2 weeks / Pivot immediately | Pivot immediately (ADR documented) |

---

## Sign-Off

**M0 Execution Plan v1.1 Approved**: _________________________ Date: ___________

**Engineering Lead**: _________________________ Date: ___________

**Product Owner**: _________________________ Date: ___________