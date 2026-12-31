# Performance Architecture — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Performance Targets (PRD §7)

| Metric | Target | Measurement |
|---|---|---|
| Startup | <3s to dashboard on SSD | Cold start, no cache |
| Canvas Pan/Zoom | 60 fps @ 1,000 objects | Sustained 10s |
| Canvas Pan/Zoom | ≥30 fps @ 5,000 objects | Sustained 10s |
| Board Open | <2s for 5,000 objects | Dashboard → board ready |
| Memory | <1 GB for 5,000 objects | RSS after 30min session |

---

## Optimization Layers

### Layer 1: React Flow Built-ins (ADR-0001)

| Feature | Config | Impact |
|---|---|---|
| Viewport Culling | `onlyRenderVisibleElements={true}` | Only mounts nodes in viewport + margin |
| Per-ID Subscription | `useNodesState(selector)` | Single node update ≠ full re-render |
| Memoized Node Types | `React.memo` + stable refs | Prevents unnecessary reconciliation |

### Layer 2: Custom LOD (Level of Detail)

```typescript
const LOD_CONFIG = {
  thresholds: [
    { zoom: 1.0,   detail: 'full',      labels: true,  strokes: 'full' },
    { zoom: 0.5,   detail: 'full',      labels: true,  strokes: 'full' },
    { zoom: 0.25,  detail: 'simplified', labels: false, strokes: 'simplified' },
    { zoom: 0.1,   detail: 'minimal',   labels: false, strokes: 'bbox' },
    { zoom: 0.05,  detail: 'culled',    labels: false, strokes: 'none' },
  ],
  
  simplifications: {
    sticky: (detail) => detail === 'minimal' ? <Rect/> : <StickyContent/>,
    shape: (detail) => detail === 'bbox' ? <Rect/> : <ShapePath/>,
    connector: (detail) => detail === 'minimal' ? <Line/> : <CurvedPath/>,
    text: (detail) => detail !== 'full' ? null : <TextRuns/>,
  }
};
```

### Layer 3: Spatial Index (R-tree)

```typescript
// packages/shared/src/spatial/rtree.ts
class RTreeIndex {
  private tree: RBush<ItemSpatialEntry>;
  
  insert(item: Item): void {
    this.tree.insert({
      minX: item.x,
      minY: item.y,
      maxX: item.x + item.width,
      maxY: item.y + item.height,
      itemId: item.id,
    });
  }
  
  queryViewport(viewport: Rect, margin = 100): UUID[] {
    return this.tree.search({
      minX: viewport.x - margin,
      minY: viewport.y - margin,
      maxX: viewport.x + viewport.width + margin,
      maxY: viewport.y + viewport.height + margin,
    }).map(e => e.itemId);
  }
  
  // Connector index by bounding box
  private connectorTree: RBush<ConnectorSpatialEntry>;
}
```

### Layer 4: Object Pooling

```typescript
// packages/ui/src/canvas/node-pool.ts
class NodeComponentPool {
  private pools = new Map<string, React.ComponentType[]>();
  
  acquire(type: string): React.ComponentType | null {
    const pool = this.pools.get(type);
    return pool?.pop() || null;
  }
  
  release(type: string, component: React.ComponentType): void {
    const pool = this.pools.get(type) || [];
    if (pool.length < 50) pool.push(component); // Max 50 per type
    this.pools.set(type, pool);
  }
}
```

### Layer 5: Lazy Hydration

```typescript
// Board load: 2-phase
async function loadBoard(boardId: UUID): Promise<void> {
  // Phase 1: Parse + proxy (fast, <500ms)
  const raw = await ipcClient.invoke('board:get', boardId);
  const proxies = createItemProxies(raw.items); // Lightweight objects
  
  // Phase 2: Hydrate visible (async, idle callbacks)
  const visibleIds = spatialIndex.queryViewport(initialViewport);
  await hydrateItems(visibleIds);
  
  // Phase 3: Background hydrate rest
  scheduleIdleCallback(() => hydrateItems(restIds));
}
```

---

## Rendering Pipeline

```
Frame Start (requestAnimationFrame)
       │
       ▼
┌─────────────────────────────────────────────┐
│ 1. Viewport Change Detection                │
│    - Pan/zoom → new viewport rect           │
│    - Query R-tree for visible items         │
└────────────┬────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────┐
│ 2. LOD Calculation                          │
│    - For each visible item: compute detail  │
│    - Batch by detail level                  │
└────────────┬────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────┐
│ 3. React Reconciliation                     │
│    - Per-ID subscription → only changed     │
│    - Node pool → reuse components           │
│    - Memoized connectors → path cache       │
└────────────┬────────────────────────────────┘
             │
             ▼
┌─────────────────────────────────────────────┐
│ 4. DOM Render                               │
│    - SVG for connectors (React Flow)        │
│    - Canvas for freehand (offscreen)        │
│    - HTML for UI overlays                   │
└────────────┬────────────────────────────────┘
             │
             ▼
       Frame End
```

---

## Memory Management

### Budget Allocation (5,000 objects)

| Component | Target | Strategy |
|---|---|---|
| React Flow nodes | 200 MB | Virtualization + pooling |
| Connectors | 50 MB | Path caching + simplification |
| Undo stack | 50 MB | Delta compression, 200 max |
| Asset thumbnails | 100 MB | LRU cache, downsampled |
| Shaped text cache | 50 MB | LRU 1000 entries |
| SQLite cache | 50 MB | `PRAGMA cache_size = -32768` |
| JS heap (React, state) | 200 MB | Memoization, cleanup |
| **Total** | **~700 MB** | **<1 GB target** |

### GC Pressure Reduction

- Object pooling for node components
- Reuse connector path objects
- WeakMap for temporary caches
- Avoid inline object creation in render loop
- `requestIdleCallback` for non-urgent work

---

## Benchmarking Infrastructure

### Automated Benchmarks

```typescript
// tests/performance/benchmarks.ts
interface BenchmarkResult {
  name: string;
  fps: { avg: number; min: number; p95: number };
  frameTime: { avg: number; max: number };
  memory: { heapUsed: number; rss: number };
  duration: number;
}

async function runBenchmarks(): Promise<BenchmarkResult[]> {
  const results: BenchmarkResult[] = [];
  
  // Bench 1: Mount 5k nodes
  results.push(await bench('mount-5k', () => mountNodes(5000)));
  
  // Bench 2: Pan at 5k
  results.push(await bench('pan-5k', () => simulatePan(5000, 1000)));
  
  // Bench 3: Zoom at 5k
  results.push(await bench('zoom-5k', () => simulateZoom(5000, 0.1, 4.0)));
  
  // Bench 4: Drag single node at 5k
  results.push(await bench('drag-1-of-5k', () => simulateDrag(5000)));
  
  // Bench 5: Connect 2 nodes at 5k
  results.push(await bench('connect-5k', () => simulateConnect(5000)));
  
  // Bench 6: Board load 5k
  results.push(await bench('load-5k', () => loadBoard(5000)));
  
  // Bench 7: Memory over 30min
  results.push(await bench('memory-30min', () => memoryStress(30*60*1000)));
  
  return results;
}
```

### CI Integration

```yaml
# .github/workflows/performance.yml
jobs:
  benchmark:
    runs-on: windows-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
      - run: npm ci
      - run: npm run build
      - run: npm run test:perf
        env:
          PERF_THRESHOLD_FPS_1K: 60
          PERF_THRESHOLD_FPS_5K: 30
          PERF_THRESHOLD_LOAD_MS: 2000
          PERF_THRESHOLD_MEMORY_MB: 1024
```

---

## Performance Regression Detection

| Metric | Baseline | Alert Threshold | Action |
|---|---|---|---|
| Mount 5k | 1.8s | >2.5s | Investigate |
| Pan 5k (avg fps) | 45 | <35 | Investigate |
| Zoom 5k (avg fps) | 40 | <30 | Investigate |
| Drag 1 of 5k | 8ms | >16ms | Block PR |
| Board load 5k | 1.2s | >2s | Block PR |
| Memory 30min | 650MB | >900MB | Investigate |

---

## Profiling Tools

| Tool | Purpose |
|---|---|
| React DevTools Profiler | Component render times |
| Chrome DevTools Performance | Frame timeline, JS heap |
| `performance.mark`/`measure` | Custom instrumentation |
| `electron-perf` | Main process profiling |
| `heapdump` + `chrome://inspect` | Memory leak detection |

---

## Optimization Checklist (Per Release)

- [ ] Run full benchmark suite
- [ ] Compare vs baseline (last release)
- [ ] Profile top 3 slowest operations
- [ ] Verify memory <1GB at 5k
- [ ] Check bundle size (gzipped)
- [ ] Verify no new memory leaks
- [ ] Test on minimum spec machine (4GB RAM, HDD)

---

## Related Documents

- ADR-0001 (Canvas Engine Selection)
- ADR-0008 (Canvas Performance Architecture)
- C4_COMPONENTS.md (Canvas Engine components)
- RUNTIME_ARCHITECTURE.md (Memory management)