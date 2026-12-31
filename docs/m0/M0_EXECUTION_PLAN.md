# M0 Execution Plan — Technical Validation

Version: 1.0
Date: 2026-12-31

---

## Readiness Review Summary

**Status**: ⚠️ **BLOCKING ISSUES FOUND** - Must resolve before implementation

### Critical Issues Across All 5 Prototypes

| Prototype | Blocking Issues |
|---|---|
| **Canvas Performance** | - Incorrect React Flow v12+ selector API usage<br>- Object pooling with `React.ReactElement` won't work<br>- LOD system not integrated with React Flow<br>- `performance.memory` / `getRSS()` unavailable in renderer |
| **Arabic Editing** | - `detectDirection`, `shapedToSVGText`, `computeExportLayout` undefined<br>- Async worker + sync `shapeCache.get()` race condition<br>- `pdf-lib.drawGlyphs` doesn't exist<br>- Tiptap integration but Tiptap out of scope |
| **SQLite Autosave** | - `db` reference missing in AutosaveWriter<br>- `debounceTimers` used before declaration<br>- `executeOperation` not defined in class<br>- `window.onePillar.invoke` preload API undefined |
| **Crash Recovery** | - `currentBoardId`, `executeOperation`, `hashData` undefined<br>- `restoreFromSnapshot`, `restoreFromBackup` not implemented<br>- `fs.sync()` doesn't exist<br>- Test helpers (`waitForReady`, `invoke`, `spawnApp`) undefined |
| **Export Rendering** | - 20+ functions used but not defined<br>- `pdf-lib.drawSVGPath`, `drawGlyphs` don't exist<br>- `layout` out of scope in `drawConnectorPDF`<br>- No font subsetting implementation |

### Cross-Cutting Dependencies (Missing Foundation)

1. **No monorepo structure** - npm workspaces, TypeScript project references
2. **No Electron app skeleton** - main/preload/renderer entry points
3. **No shared types package** - `@onepillar/domain` with Zod schemas
4. **No design token build** - tokens → CSS vars + TS types
5. **No CI/CD pipeline** - typecheck, test, build
6. **No preload IPC contracts** - typed `window.onePillar` API

---

## Revised M0 Phase Structure

### Phase 0: Foundation (Week 1-2) — **SEQUENTIAL, REQUIRED**

| Task | Description | Dependencies |
|---|---|---|
| F0.1 | Initialize monorepo with npm workspaces | - |
| F0.2 | Configure TypeScript (strict, project refs) | F0.1 |
| F0.3 | Set up Vite (renderer) + esbuild (main/preload) | F0.1 |
| F0.4 | Electron security config (CSP, sandbox, context isolation) | F0.3 |
| F0.5 | Create `@onepillar/domain` package (types, Zod schemas) | F0.2 |
| F0.6 | Create `@onepillar/design-tokens` package (build script) | F0.2 |
| F0.7 | Design token build pipeline (JSON → CSS vars + TS) | F0.6 |
| F0.8 | Preload IPC contract definitions | F0.5 |
| F0.9 | CI/CD pipeline (typecheck, test, build) | F0.1-F0.8 |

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
│  starts week 3)  │                    │                            │
└──────────────────┴────────────────────┴────────────────────────────┘
```

**Safe Parallelization Rules:**
- WS-1, WS-2, WS-3 can run in parallel (different code paths)
- WS-4 depends on WS-1 (layout engine) + WS-2 (Arabic shaping) → starts Week 3
- Each workstream in isolated git worktree

### Phase 2: Integration & Validation (Week 6-8)

| Task | Description |
|---|---|
| V1 | Run all benchmarks on target hardware |
| V2 | Cross-prototype integration tests (Canvas + Arabic + Export) |
| V3 | Chaos test suite execution |
| V4 | Visual regression baseline capture |
| V5 | Go/No-go decision documentation |

---

## Workstream Definitions

### WS-1: Canvas Performance (4 weeks)

**Isolated Worktree:** `m0-canvas-perf`

**Corrected Technical Approach:**

```typescript
// React Flow v12+ selector hooks (correct API)
import { useNode, useEdge, useNodes, useEdges } from '@xyflow/react';

// Per-node subscription - correct v12+ pattern
function StickyNode({ id }: { id: string }) {
  const node = useNode(id); // Re-renders ONLY when this node changes
  return <div className="sticky">{node.data.text}</div>;
}

// LOD via React Flow's built-in + custom
<ReactFlow
  onlyRenderVisibleElements
  onlyRenderVisibleElementsPadding={200}
  // Custom LOD: swap node component at zoom thresholds
  nodeTypes={{
    sticky: useMemo(() => getLODComponent(zoom), [zoom]),
  }}
/>

// Spatial index: maintained in Main process, queried via IPC
// Object pooling: Not needed with per-ID subscriptions

// Memory benchmark: use `process.memoryUsage()` in Main, 
// `performance.measureUserTiming()` in Renderer
```

**Deliverables:**
- `packages/canvas-proto/src/` - Working prototype
- `m0-canvas-performance-report.md` with benchmarks
- Go/No-go for React Flow

**Acceptance Criteria:**
- [ ] Mount 5k nodes < 2s
- [ ] Pan 1k ≥ 60fps, Pan 5k ≥ 30fps
- [ ] Zoom 1k ≥ 60fps, Zoom 5k ≥ 30fps
- [ ] Drag 1 of 5k < 16ms/frame
- [ ] Memory 30min < 1GB RSS, no leak trend

### WS-2: Arabic Editing (4 weeks)

**Isolated Worktree:** `m0-arabic-editing`

**Corrected Technical Approach:**

```typescript
// detectDirection implementation
function detectDirection(text: string): 'rtl' | 'ltr' {
  const rtlChars = /[\u0590-\u08FF\uFB1D-\uFDFF\uFE70-\uFEFF]/;
  const ltrChars = /[A-Za-z]/;
  const rtl = text.match(rtlChars)?.length || 0;
  const ltr = text.match(ltrChars)?.length || 0;
  return rtl > ltr ? 'rtl' : 'ltr';
}

// Shaped text cache with async worker
class ShapeCache {
  private cache = new Map<string, Promise<ShapedRun[]>>();
  
  async get(key: string): Promise<ShapedRun[]> {
    if (!this.cache.has(key)) {
      this.cache.set(key, this.shapeWorker(key));
    }
    return this.cache.get(key)!;
  }
  
  private async shapeWorker(key: string): Promise<ShapedRun[]> {
    // Post to worker, await response
  }
}

// PDF export: pdf-lib uses drawText, not drawGlyphs
// Use harfbuzzjs to get glyph positions, then drawText with positioned glyphs
// OR: use pdf-lib's built-in font layout (limited RTL support)
// Decision: prototype both, measure

// SVG export: embed WOFF2 base64, use <text> with glyph positioning
// Avoid <textPath> for Arabic
```

**Deliverables:**
- `packages/arabic-proto/src/` - Working prototype
- `m0-arabic-editing-report.md` with 27 test cases
- Visual regression baselines

**Acceptance Criteria:**
- [ ] All 27 Arabic test cases pass
- [ ] Visual regression: 0 pixel diff
- [ ] First shape < 200ms, cached < 5ms
- [ ] Works in light/dark themes
- [ ] Works with 200% system font scaling

### WS-3: SQLite Autosave + Crash Recovery (4 weeks)

**Isolated Worktree:** `m0-sqlite-autosave`

**Corrected Technical Approach:**

```typescript
// Main process: single writer, WAL + FULL
// debounceTimers declared before use
class AutosaveWriter {
  private queues = new Map<string, AutosaveOperation[]>();
  private debounceTimers = new Map<string, NodeJS.Timeout>();
  private maxAgeTimers = new Map<string, NodeJS.Timeout>();
  private processing = new Set<string>();
  
  // flush() uses this.debounceTimers, this.maxAgeTimers correctly
}

// IPC preload contract (context bridge)
contextBridge.exposeInMainWorld('onePillar', {
  autosave: {
    batch: (payload: AutosaveBatch) => ipcRenderer.invoke('autosave:batch', payload),
    flush: (boardId: string) => ipcRenderer.invoke('autosave:flush', boardId),
  },
  // ... other APIs
});

// Crash simulation: use `child_process.spawn` + `process.kill('SIGKILL')`
// Power loss: `fs.promises.sync()` (Node.js 22+) or native module
// WAL corruption: manually truncate -wal file
```

**Deliverables:**
- `packages/autosave-proto/src/` - Working prototype
- `m0-sqlite-autosave-report.md` with benchmarks
- `m0-crash-recovery-report.md` with chaos tests

**Acceptance Criteria:**
- [ ] Autosave latency: avg <500ms, max <2000ms
- [ ] Write throughput > 10k ops/sec
- [ ] Checkpoint 10MB < 100ms
- [ ] Crash recovery: ≤2s data loss all scenarios
- [ ] DB integrity always "ok"
- [ ] No memory leaks in writer queue

### WS-4: Export Rendering (4 weeks, starts Week 3)

**Isolated Worktree:** `m0-export-rendering`

**Dependencies:** WS-1 (layout engine), WS-2 (Arabic shaping)

**Corrected Technical Approach:**

```typescript
// Shared layout engine (used by all 3 exporters)
function computeExportLayout(board: Board, scope: ExportScope, dpi: number): ExportLayout {
  // Returns items with pre-computed shapedText from WS-2 cache
}

// PNG: Canvas 2D context
// SVG: Native SVG elements + embedded WOFF2
// PDF: pdf-lib + fontkit for subsetting
//   - Use pdf-lib drawText with positioned glyphs
//   - For Arabic: harfbuzzjs → glyph advances → manual positioning
//   - pdf-lib DOES support drawText with x/y per character

// Font subsetting: fontkit.createSubset(fontBuffer, glyphIds)
// Font embedding: base64 WOFF2 in SVG, subset in PDF
```

**Deliverables:**
- `packages/export-proto/src/` - Working prototype
- `m0-export-rendering-report.md` with visual regression

**Acceptance Criteria:**
- [ ] 24 visual regression tests pass (0 pixel diff)
- [ ] All functional export tests pass
- [ ] Arabic validation: all 27 cases in exports
- [ ] Performance: PNG 5k < 10s, SVG 5k < 5s, PDF 5k < 15s
- [ ] Memory < 500MB peak at 5k

---

## Git Worktree Setup

```bash
# From repo root
git worktree add ../onepillar-m0-canvas m0-canvas-perf
git worktree add ../onepillar-m0-arabic m0-arabic-editing
git worktree add ../onepillar-m0-sqlite m0-sqlite-autosave
git worktree add ../onepillar-m0-export m0-export-rendering
```

Each worktree:
- Own `package.json` (linked to root workspaces)
- Own `tsconfig.json` (extends root)
- Own test/benchmark runners
- Reports written to `docs/m0/` in main worktree

---

## Week-by-Week Schedule

### Week 1: Foundation (Main Worktree)
| Day | Tasks |
|---|---|
| Mon | F0.1-F0.3: Monorepo, TS, Vite/esbuild |
| Tue | F0.4-F0.5: Electron security, @onepillar/domain |
| Wed | F0.6-F0.7: Design tokens, build pipeline |
| Thu | F0.8-F0.9: IPC contracts, CI/CD |
| Fri | Validate foundation, create worktrees |

### Week 2: Foundation + WS-1/2/3 Start
| Day | Main | WS-1 | WS-2 | WS-3 |
|---|---|---|---|---|
| Mon | Fix CI | React Flow setup | Font loading | SQLite config + schema |
| Tue | | Custom nodes | BiDi worker | AutosaveWriter |
| Wed | | Viewport + minimap | Shaped cache | IPC handlers |
| Thu | | Per-ID subscriptions | StickyNode integration | Renderer client |
| Fri | | Benchmark harness | 5 test cases | Benchmark harness |

### Week 3: WS-1/2/3 Continue + WS-4 Starts
| Day | WS-1 | WS-2 | WS-3 | WS-4 |
|---|---|---|---|---|
| Mon | LOD system | TextNode, connectors | Crash recovery startup | Layout engine |
| Tue | Spatial index | DocumentNode (basic) | Snapshot service | PNG exporter |
| Wed | Object pooling | Export integration | Chaos test infra | SVG exporter |
| Thu | Benchmarks: mount, pan | Visual regression setup | Test 1-2: typing, connectors | PDF exporter |
| Fri | Benchmarks: zoom, drag | Perf benchmarks | Test 3: power loss | Font subsetting |

### Week 4: WS-1/2/3 Complete + WS-4 Continue
| Day | WS-1 | WS-2 | WS-3 | WS-4 |
|---|---|---|---|---|
| Mon | Memory benchmark | All 27 test cases | Test 4: corruption | All object types |
| Tue | Profile bottlenecks | Export validation | Test 5: concurrent | Visual regression |
| Wed | Optimize | Document results | Test 6: WAL growth | Perf benchmarks |
| Thu | Document results | | Document results | Document results |
| Fri | **WS-1 COMPLETE** | **WS-2 COMPLETE** | **WS-3 COMPLETE** | |

### Week 5: WS-4 Complete
| Day | WS-4 |
|---|---|
| Mon | Arabic validation in exports |
| Tue | Large board (5k) performance |
| Wed | Memory profiling |
| Thu | Final visual regression |
| Fri | **WS-4 COMPLETE** |

### Week 6-7: Integration & Validation
| Day | Tasks |
|---|---|
| Mon-Tue | Cross-prototype integration tests |
| Wed-Thu | Full chaos suite, visual regression |
| Fri | Go/No-go decision meeting |

### Week 8: Documentation & Handoff
| Day | Tasks |
|---|---|
| Mon-Wed | Final reports, ADR updates if pivots needed |
| Thu | Architecture decision review |
| Fri | **M0 GATE COMPLETE** |

---

## Risk Register (Updated)

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| React Flow fails 5k benchmarks | Medium | High | Fallback: Custom Canvas 2D (2-3 weeks) |
| harfbuzzjs WASM load fails | Low | High | Fallback: Canvas `direction` CSS |
| SQLite `synchronous=FULL` too slow on HDD | Medium | Medium | Require SSD, document |
| pdf-lib Arabic glyph positioning broken | Medium | High | Prototype early, fallback to rasterized text in PDF |
| Cross-prototype integration failures | Medium | High | Shared types from Phase 0, weekly sync |
| Visual regression flakiness | Medium | Medium | Fixed viewport, deterministic seeds |

---

## Resource Requirements

| Resource | Spec | Status |
|---|---|---|
| Engineer | 1 full-stack | ✅ |
| Worktrees | 4 parallel | 🔄 Need setup |
| Hardware | 16GB RAM, SSD, GPU | ✅ |
| Fonts | Noto Sans Arabic + Inter Variable | 🔄 Download |
| CI | GitHub Actions Windows | ✅ |

---

## Go/No-Go Criteria (M0 Gate)

**ALL must pass to proceed to R1:**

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

## Sign-Off

**M0 Execution Plan Approved**: _________________________ Date: ___________

**Engineering Lead**: _________________________ Date: ___________

**Product Owner**: _________________________ Date: ___________