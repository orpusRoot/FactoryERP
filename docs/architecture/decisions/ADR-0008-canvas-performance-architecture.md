# ADR-0008: Canvas Performance Architecture

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD targets (NF-2, NF-3, NF-4):
- 60 fps at 1,000 objects
- ≥30 fps at 5,000 objects
- Board open <2s for 5,000 objects
- Memory <1GB for 5,000 objects

## Decision

**Multi-layer optimization: React Flow virtualization + custom LOD + spatial indexing + object pooling + lazy hydration**.

### Layer 1: React Flow Built-ins
- `onlyRenderVisibleElements={true}` (viewport culling)
- Per-ID subscription (`useNodesState` selector)
- `nodeTypes`/`edgeTypes` memoized

### Layer 2: Custom LOD (Level of Detail)
```typescript
const LOD_THRESHOLDS = {
  FULL: 1.0,      // zoom >= 100%: full detail
  SIMPLE: 0.25,   // 25-100%: simplified shapes, no labels
  MINIMAL: 0.1,   // 10-25%: bounding boxes only
  CULLED: 0.05,   // <10%: not rendered
};
```

### Layer 3: Spatial Index (R-tree)
- Items: R-tree for viewport query (O(log n))
- Connectors: Index by bounding box
- Only items in viewport + margin mounted

### Layer 4: Object Pooling
- Reuse node component instances for same type
- Pool per node type (sticky, shape, frame, etc.)
- Reduces GC pressure during pan/zoom

### Layer 5: Lazy Hydration
- Board load: parse JSON → create lightweight proxies
- Hydrate (mount React components) only for visible items
- Background hydration for rest (idle callbacks)

### Layer 6: Connector Optimization
- Cache routed paths
- Incremental routing (only affected connectors on move)
- Simplify paths at low zoom (fewer segments)

## Performance Budget (Per Frame @ 60fps = 16.67ms)

| Operation | Budget | Technique |
|---|---|---|
| Viewport query (R-tree) | <1ms | Spatial index |
| React reconciliation | <4ms | Per-ID subscription, memo |
| Layout calculation | <2ms | Cached, incremental |
| Render (DOM) | <6ms | LOD, virtualization |
| Input handling | <2ms | Debounced, batched |
| **Total** | **<15ms** | **Headroom for GC** |

## Memory Budget

| Component | Target |
|---|---|
| React Flow nodes (5k) | ~200MB |
| Undo stack (200 commands) | ~50MB |
| Asset cache (thumbnails) | ~100MB |
| Shaped text cache | ~50MB |
| SQLite cache | ~50MB |
| **Total** | **~450MB** (<1GB) |

## Verification

M0 Benchmarks (automated):
- `npm run bench:canvas` — 5k nodes, pan/zoom/drag
- `npm run bench:memory` — 30min session, heap tracking
- `npm run bench:load` — board open time
- `npm run bench:autosave` — 100 edits/sec latency

---

## Related Requirements

- NF-2, NF-3, NF-4
- CV-1, CV-2
- DG-1, DG-18 (connector perf)