# ADR-0004: Vector/Raster Export Pipeline

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires export to PNG, SVG, PDF (WS-6) with correct Arabic RTL rendering (CV-6, NF-7).

## Decision

**Three-path export pipeline sharing core layout calculation**:

### 1. PNG (Raster)
- Render React Flow canvas to offscreen `<canvas>` at target DPI (72/150/300)
- Use `canvas.toDataURL('image/png')` or `toBlob()`
- Arabic: pre-shaped glyphs drawn via `fillText` with explicit advances

### 2. SVG (Vector)
- Serialize React Flow nodes/edges to SVG elements
- Custom nodes → SVG equivalents (rect, path, text, image, group)
- Arabic: embed Noto Sans Arabic WOFF2 + `<text direction="rtl">` with shaped glyph positions
- Connectors: `<path>` with markers for arrowheads
- Fonts: `@font-face` with embedded WOFF2

### 3. PDF (Vector + Selectable Text)
- Use `pdf-lib` for programmatic PDF generation
- Arabic: `harfbuzzjs` shaping → glyph positions → `pdf-lib` glyph drawing
- Embed font subset per document (fontkit)
- Images: embed as JPEG/PNG
- Multi-page: frames as pages (DS-5), board as single page

### Shared Layout Engine

```
Export Request (selection/frame/board)
         │
         ▼
┌────────────────────────────────────┐
│ Compute Layout                     │
│ - Visible items in export bounds   │
│ - Coordinate transform (canvas→export)│
│ - Z-order sort                     │
│ - Connector routing (same as canvas)│
└────────────┬───────────────────────┘
             │
     ┌───────┼───────┐
     ▼       ▼       ▼
   PNG     SVG     PDF
```

## Consequences

### Positive
- Single layout calculation ensures visual consistency
- Arabic shaping shared (harfbuzzjs for SVG/PDF, Canvas for PNG)
- Selectable text in SVG/PDF
- Font embedding guarantees fidelity

### Negative
- Three export implementations to maintain
- PDF generation complex (pdf-lib + harfbuzzjs)
- SVG font embedding increases file size (~180KB)

## Verification

Visual Regression Tests:
- Arabic text in all 3 formats matches canvas
- Connector geometry identical
- Image quality at 300 DPI PNG
- PDF text selectable and searchable

---

## Related Requirements

- WS-6 (Export Formats)
- CV-6 (Arabic RTL)
- NF-7 (Accessibility - selectable text)
- DS-5 (Presentation - frame export)