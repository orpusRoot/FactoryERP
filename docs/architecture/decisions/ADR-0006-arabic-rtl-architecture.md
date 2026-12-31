# ADR-0006: Arabic/RTL Architecture

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires: "Correct RTL rendering and editing for Arabic and mixed text" (CV-6) across all text-bearing objects and export formats (PNG, SVG, PDF).

## Decision

**Two-pass pipeline: BiDi (UAX#9) + HarfBuzz shaping, cached per text run, rendered via platform-appropriate method**.

### Pipeline

```
Logical Text (Unicode)
         │
         ▼
┌──────────────────────────────────────┐
│ BiDi Algorithm (bidi-shaper)         │
│ - Paragraph direction detection      │
│ - Run reordering (visual order)      │
│ - Number/punctuation handling        │
└────────────┬─────────────────────────┘
             │
             ▼
┌──────────────────────────────────────┐
│ Arabic Shaping (harfbuzzjs WASM)     │
│ - Contextual forms (init/med/final)  │
│ - Ligatures (lam-alef, etc.)         │
│ - Diacritic positioning              │
│ - Glyph advances + offsets           │
└────────────┬─────────────────────────┘
             │
             ▼
    Shaped Run[] (glyphs, positions, clusters)
             │
     ┌───────┼───────┐
     ▼       ▼       ▼
  Canvas   SVG     PDF
```

### Rendering per Platform

| Platform | Method |
|---|---|
| **Canvas (React Flow nodes)** | `fillText` per run with explicit `x` advance; `direction: 'rtl'` on wrapper |
| **SVG Export** | Embed Noto Sans Arabic WOFF2; `<text direction="rtl">` with `x`/`y` per glyph run |
| **PDF Export** | `pdf-lib` + `harfbuzzjs` → glyph IDs + positions → `drawGlyphs`; embed font subset |

### Caching Strategy

```typescript
interface ShapedRunCache {
  key: string; // hash of (text + direction + font + size)
  runs: ShapedRun[];
  timestamp: number;
}

// LRU cache, max 1000 entries, invalidate on font/size change
const shapedCache = new LRUCache<string, ShapedRun[]>({ max: 1000 });
```

### Input Handling

- `<textarea>` / `contentEditable` with `dir="auto"` for logical editing
- Cursor movement: logical (browser native)
- Selection: logical range → map to visual for highlight
- Composition events: defer shaping until commit

## Consequences

### Positive
- Correct rendering in all contexts
- Single shaping pipeline shared across export formats
- Selectable text in SVG/PDF
- Font embedding guarantees fidelity

### Negative
- WASM load (~200KB) for harfbuzzjs (async, in Worker)
- Shaping latency on first edit (cached thereafter)
- SVG font embedding adds ~180KB/file
- PDF generation complexity (pdf-lib + harfbuzzjs)

## Verification

M0 Arabic Test Matrix (27 cases):
- Pure Arabic, mixed, numbers, punctuation, parentheses, nested
- All object types: sticky, text, document, table, connector label, mind map
- All exports: PNG, SVG, PDF
- Cursor/selection behavior

---

## Related Requirements

- CV-6 (Arabic RTL)
- WS-6 (Export Formats)
- DS-1 (Documents)
- DS-2 (PDF Import/Export)
- PL-3 (Table)
- DG-2, DG-4, DG-6 (Diagrams)
- NF-7 (Accessibility)