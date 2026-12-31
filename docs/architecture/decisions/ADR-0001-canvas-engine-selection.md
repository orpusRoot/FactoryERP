# ADR-0001: Canvas Engine Selection

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead
**Consulted**: Product Owner

---

## Context

OnePillar requires an infinite canvas supporting 5,000+ objects at 30+ fps with:
- Custom nodes (sticky, shapes, frames, images, PDFs, documents, mind maps)
- Connectors (straight, elbow, curved) bound to anchors
- Viewport controls (zoom, pan, minimap)
- Selection, transform, align, distribute
- Integration with Tiptap (rich text), perfect-freehand (inking), PDF.js (PDF viewing)

## Decision

**Use React Flow (xyflow) v12+** as the primary canvas engine.

## Alternatives Considered

| Alternative | Verdict | Reason |
|---|---|---|
| tldraw | Rejected | Requires license key for production (PRD constraint) |
| Excalidraw | Rejected | Finished editor, not extensible for custom nodes (tables, documents, shared records) |
| Custom Canvas 2D | Fallback | If React Flow fails M0 benchmarks; 2-3 weeks implementation |
| Konva/React-Konva | Rejected | No built-in connector system, viewport, minimap; more boilerplate |

## Consequences

### Positive
- MIT license, no cost
- Built-in viewport, minimap, controls, background grid
- First-class custom nodes/edges as React components
- Per-ID subscription (v12+) gives 3-4x performance at 10k nodes
- TypeScript first-class
- Active maintenance, large community

### Negative
- React reconciliation overhead at scale (mitigated by virtualization)
- Bundle size ~180KB (acceptable)
- Three-system integration complexity (React Flow + Tiptap + perfect-freehand)

## Verification

M0 Prototype benchmarks:
- Mount 5k nodes <2s
- Pan/zoom 5k nodes ≥30fps
- Single node drag <16ms
- Memory <1GB at 5k nodes

If failed → pivot to custom Canvas 2D renderer.

---

## Related Requirements

- NF-2 (Canvas Performance)
- NF-3 (Board Load)
- NF-4 (Memory)
- CV-1, CV-2, CV-5
- DG-1, DG-2, DG-3, DG-4
- OB-1, OB-2, OB-3