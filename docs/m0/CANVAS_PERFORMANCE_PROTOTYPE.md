# M0 Prototype: Canvas Performance Validation

Version: 1.0
Date: 2026-12-31

---

## Objective

Validate that React Flow (xyflow) v12+ with custom optimizations meets PRD performance targets:
- 60 fps pan/zoom at 1,000 objects
- ≥30 fps at 5,000 objects
- Board open <2s for 5,000 objects
- Memory <1 GB for 5,000-object board

---

## Prototype Scope

**In Scope**:
- React Flow canvas with 5,000 nodes
- Custom node types (sticky, shape, frame)
- Connectors (straight, elbow, curved)
- Viewport culling + LOD
- Spatial index (R-tree)
- Object pooling
- Pan, zoom, drag, connect interactions
- Memory profiling

**Out of Scope**:
- Tiptap editor integration
- perfect-freehand integration
- PDF.js integration
- Autosave
- Export pipeline
- Arabic shaping

---

## Technical Approach

### 1. React Flow Configuration

```typescript
// Prototype canvas setup
<ReactFlow
  nodes={nodes}
  edges={edges}
  onNodesChange={onNodesChange}
  onEdgesChange={onEdgesChange}
  nodeTypes={nodeTypes}
  edgeTypes={edgeTypes}
  onlyRenderVisibleElements={true}
  onlyRenderVisibleElementsPadding={200}
  minZoom={0.05}
  maxZoom={4.0}
  snapToGrid={false}
  connectionMode={ConnectionMode.Loose}
/>
```

### 2. Per-ID Subscription (Critical for Performance)

```typescript
// Instead of useNodesState() which returns all nodes
const node = useNodesState((nodes) => nodes.find(n => n.id === nodeId));
// Or use selector hook
const node = useNode(nodeId);
```

### 3. Custom Node Components (Memoized)

```typescript
const StickyNode = React.memo(({ data, selected, ...props }) => {
  // Only re-renders when data/content changes
  return (
    <div className="sticky-node" style={{ backgroundColor: data.color }}>
      <textarea value={data.text} onChange={handleChange} />
    </div>
  );
}, (prev, next) => 
  prev.data.text === next.data.text && 
  prev.selected === next.selected &&
  prev.dragging === next.dragging
);
```

### 4. LOD System

```typescript
const LOD_THRESHOLDS = [
  { zoom: 1.0, detail: 'full' },
  { zoom: 0.5, detail: 'full' },
  { zoom: 0.25, detail: 'simplified' },
  { zoom: 0.1, detail: 'minimal' },
  { zoom: 0.05, detail: 'culled' },
];

function getLOD(zoom: number): LODLevel {
  return LOD_THRESHOLDS.find(t => zoom >= t.zoom)?.detail || 'culled';
}
```

### 5. Spatial Index (R-tree)

```typescript
import { RBush } from 'rbush';

const itemTree = new RBush<ItemEntry>(['minX', 'minY', 'maxX', 'maxY']);
const connectorTree = new RBush<ConnectorEntry>(['minX', 'minY', 'maxX', 'maxY']);

function queryViewport(viewport: Rect, margin = 100): UUID[] {
  return itemTree.search({
    minX: viewport.x - margin,
    minY: viewport.y - margin,
    maxX: viewport.x + viewport.width + margin,
    maxY: viewport.y + viewport.height + margin,
  }).map(e => e.id);
}
```

### 6. Object Pooling

```typescript
class NodePool {
  private pools = new Map<string, React.ReactElement[]>();
  
  acquire(type: string): React.ReactElement | null {
    return this.pools.get(type)?.pop() || null;
  }
  
  release(type: string, element: React.ReactElement): void {
    const pool = this.pools.get(type) || [];
    if (pool.length < 50) pool.push(element);
    this.pools.set(type, pool);
  }
}
```

---

## Benchmark Suite

### Benchmark 1: Initial Mount

```typescript
async function benchMount(): Promise<BenchmarkResult> {
  const nodeCounts = [100, 500, 1000, 2000, 5000];
  const results = [];
  
  for (const count of nodeCounts) {
    const nodes = generateNodes(count);
    const edges = generateEdges(count * 0.4);
    
    const start = performance.now();
    render(<Canvas nodes={nodes} edges={edges} />);
    const mountTime = performance.now() - start;
    
    results.push({ count, mountTime });
    
    // Cleanup
    unmount();
    await waitForGC();
  }
  
  return results;
}
```

**Target**: Mount 5,000 nodes < 2s

### Benchmark 2: Pan Performance

```typescript
async function benchPan(): Promise<BenchmarkResult> {
  const nodeCounts = [1000, 5000];
  const results = [];
  
  for (const count of nodeCounts) {
    const { canvas } = setupCanvas(count);
    
    // Warm up
    await simulatePan(canvas, 100);
    
    // Measure
    const frames: number[] = [];
    for (let i = 0; i < 100; i++) {
      const start = performance.now();
      canvas.panBy(10, 0);
      await nextFrame();
      frames.push(performance.now() - start);
    }
    
    const fps = 1000 / (frames.reduce((a, b) => a + b) / frames.length);
    results.push({ count, fps, frameTimes: frames });
  }
  
  return results;
}
```

**Target**: ≥60 fps at 1k, ≥30 fps at 5k

### Benchmark 3: Zoom Performance

```typescript
async function benchZoom(): Promise<BenchmarkResult> {
  // Similar to pan, but zoom operations
  // Test: 0.1 → 4.0 → 0.1 cycle
}
```

**Target**: ≥60 fps at 1k, ≥30 fps at 5k

### Benchmark 4: Single Node Drag

```typescript
async function benchDrag(): Promise<BenchmarkResult> {
  // Drag one node in 5k node canvas
  // Measure frame time during drag
}
```

**Target**: <16ms frame time (60fps)

### Benchmark 5: Connector Creation

```typescript
async function benchConnect(): Promise<BenchmarkResult> {
  // Create connector between two nodes in 5k canvas
  // Measure connection latency
}
```

**Target**: <100ms

### Benchmark 6: Board Load (Deserialization)

```typescript
async function benchLoad(): Promise<BenchmarkResult> {
  // Parse 5k node JSON → create proxies → hydrate visible
  // Measure time to interactive
}
```

**Target**: <2s

### Benchmark 7: Memory Stress

```typescript
async function benchMemory(): Promise<BenchmarkResult> {
  const canvas = setupCanvas(5000);
  const samples: MemorySample[] = [];
  
  // Run for 30 minutes simulated
  for (let i = 0; i < 1800; i++) {
    simulateInteraction(canvas);
    if (i % 60 === 0) {
      samples.push({
        time: i,
        heapUsed: performance.memory?.usedJSHeapSize,
        rss: getRSS(), // Node.js only
      });
    }
    await wait(1000);
  }
  
  return samples;
}
```

**Target**: RSS < 1GB, no memory leak trend

---

## Prototype Implementation Plan

### Week 1: Core Canvas
- [ ] React Flow setup with TypeScript
- [ ] Custom node types (sticky, shape, frame)
- [ ] Custom edge types (straight, elbow, curved)
- [ ] Basic viewport (pan, zoom, minimap)

### Week 2: Performance Layer
- [ ] Per-ID subscription implementation
- [ ] LOD system
- [ ] Spatial index (R-tree)
- [ ] Object pooling

### Week 3: Benchmarks
- [ ] Automated benchmark runner
- [ ] All 7 benchmarks implemented
- [ ] CI integration with thresholds

### Week 4: Validation & Tuning
- [ ] Run benchmarks on target hardware
- [ ] Profile bottlenecks (React DevTools, Chrome Performance)
- [ ] Optimize based on findings
- [ ] Document results

---

## Success Criteria

| Benchmark | Pass Threshold |
|---|---|
| Mount 5k | < 2000ms |
| Pan 1k | ≥ 60 fps |
| Pan 5k | ≥ 30 fps |
| Zoom 1k | ≥ 60 fps |
| Zoom 5k | ≥ 30 fps |
| Drag 1 of 5k | < 16ms/frame |
| Connect 5k | < 100ms |
| Load 5k | < 2000ms |
| Memory 30min | < 1GB RSS, no leak |

---

## Fallback Plan

If React Flow fails benchmarks:

| Approach | Effort | Risk |
|---|---|---|
| **Custom Canvas 2D + R-tree** | 2-3 weeks | Low (proven pattern) |
| **Konva + custom virtualization** | 2 weeks | Medium |
| **OffscreenCanvas + Worker** | 3-4 weeks | High (complex sync) |

**Decision Point**: End of Week 4. If any critical benchmark fails → pivot.

---

## Hardware Requirements for Testing

| Spec | Minimum | Recommended |
|---|---|---|
| CPU | 4 cores, 2.5 GHz | 8 cores, 3.5 GHz |
| RAM | 8 GB | 16+ GB |
| GPU | Integrated (Intel UHD 620) | Discrete (RTX 3060+) |
| Storage | SSD | NVMe SSD |
| OS | Windows 10 1903+ | Windows 11 22H2+ |

---

## Reporting

Output: `m0-canvas-performance-report.md` with:
- Benchmark results tables
- Chrome Performance profiles (screenshots)
- Memory timeline graphs
- Bottleneck analysis
- Go/No-go decision for React Flow