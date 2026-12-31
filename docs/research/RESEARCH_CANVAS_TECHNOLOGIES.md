# Research: Canvas Technologies — OnePillar

Date: 2026-12-31
Status: Complete

---

## Executive Summary

**Primary choice: React Flow (xyflow) v12+** — validated by benchmarks showing 30+ fps at 10,000 nodes with per-id subscription optimization. Meets M0 targets with virtualization + LOD.

**Key finding**: React Flow 12.11+ includes per-node/edge subscription (PR #5828) giving 3-4x speedup on drag/connect at 10k nodes. Combined with built-in viewport culling and custom LOD, meets NF-2 (60fps@1k, 30fps@5k).

---

## Technology Options Evaluated

| Library | License | Nodes @ 60fps | Virtualization | Connectors | Custom Nodes | RTL Support | Bundle Size |
|---|---|---|---|---|---|---|---|
| **React Flow (xyflow)** | MIT | 10k+ (v12+) | Built-in + per-id sub | Excellent | First-class | Via custom nodes | ~180KB |
| tldraw | Proprietary* | 5k+ | Custom | Excellent | First-class | Good | ~300KB |
| Excalidraw | MIT | 2k | Limited | Basic | Plugin | Good | ~200KB |
| Custom Canvas 2D | MIT | 50k+ | Manual | Manual | Manual | Manual | ~50KB |
| Konva/React-Konva | MIT | 10k+ | Layer-based | Manual | Good | Manual | ~150KB |

*tldraw requires license key for production use — rejected per PRD.

---

## React Flow Deep Dive

### Performance Benchmarks (Source: xyflow/xyflow#5828, reactflow.dev)

| Nodes | Operation | Before (ms) | After (ms) | Speedup |
|---|---|---|---|---|
| 1,000 | Drag | 2.14 | 0.70 | 3.1x |
| 1,000 | Connect | 1.67 | 0.36 | 4.6x |
| 10,000 | Drag | 25.5 | 8.5 | 3.0x |
| 10,000 | Select | 18.2 | 4.1 | 4.4x |

### Key Features for OnePillar

1. **Viewport Culling**: `onlyRenderVisibleElements` prop (default true) — only mounts nodes in viewport
2. **Per-ID Subscription**: `useNodesState` / `useEdgesState` with selector functions — prevents full re-render on single node change
3. **Custom Nodes/Edges**: Full React components — supports Tiptap editors, freehand canvases, PDF viewers as nodes
4. **Minimap & Controls**: Built-in (`<MiniMap />`, `<Controls />`, `<Background />`)
5. **Event System**: `onNodeDrag`, `onConnect`, `onSelectionChange` — integrates with command pattern
6. **TypeScript**: First-class types for nodes, edges, state

### Integration Architecture

```
┌─────────────────────────────────────────────────────────┐
│ React Flow Canvas (xyflow)                              │
│  ├── Nodes: Sticky, Shape, Frame, Image, PDF, Document │
│  ├── Edges: Connectors (straight/elbow/curved)         │
│  ├── Custom Node Wrappers:                              │
│  │     ├── TiptapEditorNode (DS-1)                     │
│  │     ├── FreehandNode (perfect-freehand) (OB-2)      │
│  │     ├── PdfViewerNode (PDF.js) (DS-2)               │
│  │     └── MindMapNode (elkjs) (DG-4)                  │
│  ├── Viewport: Zoom/Pan/Minimap (CV-1)                 │
│  └── Selection: Multi-select, Align, Distribute (CV-2) │
└─────────────────────────────────────────────────────────┘
```

### Performance Strategy for 5,000 Objects

| Technique | Implementation | Target |
|---|---|---|
| Viewport culling | `onlyRenderVisibleElements={true}` + custom margin | 60fps pan/zoom |
| Per-ID subscription | `useNodesState(selector)` per tool | Single-node drag <1ms |
| LOD rendering | Simplify shapes at zoom<25%; hide labels<15% | 30fps at 5k |
| Connector culling | Only render connectors with visible endpoints | Reduce edge count |
| Virtualized lists | `react-window` for layers panel, frame list | UI stays responsive |
| Object pooling | Reuse node components for same type | Reduce GC pressure |
| Debounced autosave | Batch writes, 500ms debounce, background queue | NF-7, NF-9 |

---

## Integration Risks & Mitigations

| Risk | Mitigation |
|---|---|
| **Tiptap + React Flow focus conflict** | Tiptap nodes render in React Flow but use `contentEditable`; use `onFocus`/`onBlur` to disable React Flow keyboard shortcuts when editing |
| **perfect-freehand + React Flow event routing** | Freehand tool captures pointer events at canvas level; React Flow `connectionMode` disabled when pen tool active |
| **PDF.js in React Flow node** | Render PDF to offscreen canvas → draw as image in node; lazy page load |
| **Z-order: connectors vs nodes** | React Flow renders edges behind nodes by default; frames use `zIndex` prop |
| **Memory at 5k nodes** | Profile heap; implement node component memoization; limit undo stack payload |

---

## M0 Validation Plan

| Test | Method | Pass Criteria |
|---|---|---|
| Mount 5k nodes | Script creates 5k sticky notes | <2s initial mount |
| Pan at 5k | Simulated drag 1000px | ≥30fps sustained |
| Zoom at 5k | Wheel zoom 10%→400% | ≥30fps sustained |
| Drag single node | Drag 1 of 5k | <16ms frame time |
| Connect 2 nodes | Click-drag connector | <100ms connection |
| Memory | 30min session, 5k nodes | RSS <1GB |
| Autosave + canvas | 100 edits/sec during pan | All persisted ≤2s |

---

## Decision

**Proceed with React Flow (xyflow) v12+** as primary canvas engine.

**Fallback**: If M0 benchmarks fail, implement custom Canvas 2D renderer with R-tree spatial index (estimated 2-3 weeks).

**ADR Reference**: ADR-0001 (Canvas Engine Selection), ADR-0008 (Canvas Performance Architecture)