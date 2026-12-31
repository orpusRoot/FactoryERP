# Research: Arabic/RTL Support — OnePillar

Date: 2026-12-31
Status: Complete

---

## Executive Summary

**Core challenge**: Arabic requires two invisible passes before glyphs hit screen:
1. **Unicode Bidirectional Algorithm (UAX #9)** — resolves visual order of mixed RTL/LTR runs
2. **Arabic contextual shaping** — connects letters, positions diacritics (HarfBuzz)

**Browser Canvas API fails by default** — renders raw codepoints without shaping or BiDi reordering.
**SVG `<text>` supports `direction="rtl"`** but shaping depends on font + browser.
**PDF.js has known BiDi bugs** with combining marks (Issue #22433).

**Solution**: Use `bidi-shaper` (Zero-dep, WASM-free) for logical→visual conversion + HarfBuzz shaping via `harfbuzzjs` (WASM) for PDF/SVG export. Bundle Noto Sans Arabic Variable font.

---

## The Arabic Rendering Pipeline

```
Logical Input (Unicode codepoints in reading order)
         │
         ▼
┌─────────────────────────────────────────────┐
│ 1. BiDi Algorithm (UAX #9)                  │
│    - Resolves paragraph direction (RTL/LTR) │
│    - Reorders mixed runs for visual order   │
│    - Handles numbers, punctuation, brackets │
└─────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│ 2. Arabic Shaping (HarfBuzz)                │
│    - Contextual forms: initial/medial/final │
│    - Ligatures (lam-alef, etc.)             │
│    - Diacritic positioning (marks)          │
│    - Kashida justification                  │
└─────────────────────────────────────────────┘
         │
         ▼
┌─────────────────────────────────────────────┐
│ 3. Glyph Positioning                        │
│    - Advance widths, offsets                │
│    - Cluster mapping (logical↔visual)       │
└─────────────────────────────────────────────┘
         │
         ▼
   Visual Output (positioned glyphs)
```

---

## Technology Options

### For Canvas (React Flow nodes, freehand, sticky notes)

| Approach | Library | Pros | Cons |
|---|---|---|---|
| **bidi-shaper + shaped text → Canvas** | `bidi-shaper` (JS) + `harfbuzzjs` (WASM) | Accurate, zero native deps, works in Worker | WASM load (~200KB), async init |
| **Canvas `direction` + `fontKerning`** | Native | No deps | Shaping incomplete, BiDi broken in Chrome Canvas |
| **OffscreenCanvas + shaped text** | Same as above | Main thread free | Same shaping limits |
| **SVG `<text>` in foreignObject** | Native | Browser does shaping | Heavy, not for 5k nodes |

**Recommendation**: **bidi-shaper for BiDi + harfbuzzjs for shaping** in a Web Worker. Cache shaped runs. For Canvas nodes: pre-shape on content change, store glyph positions, render via `fillText` with explicit glyph advances (Canvas `drawText` not available — use `fillText` per run with `direction` CSS on wrapper).

### For SVG Export (WS-6)

| Approach | Pros | Cons |
|---|---|---|
| **Embed shaped glyphs as `<path>`** | Pixel-perfect, no font dependency | Large file, no text selection |
| **SVG `<text>` with `direction="rtl"` + embedded font** | Selectable, smaller | Requires font subsetting, browser shaping varies |
| **SVG `<textPath>` for curved text** | Follows connector curves | WebKit bug #83712 (reversed joining) |

**Recommendation**: **Embed font subset (WOFF2) + SVG `<text direction="rtl">`** for selectable text. For connectors with labels on path: use straight `<text>` positioned at label position (avoid `<textPath>` bug).

### For PDF Export (WS-6, DS-2)

| Approach | Library | Pros | Cons |
|---|---|---|---|
| **pdf-lib + harfbuzzjs** | `pdf-lib` + `harfbuzzjs` (WASM) | Full control, embed subset, selectable | Complex, WASM in main process |
| **PDF.js rendering → canvas → PDF** | `PDF.js` | Reuses import pipeline | Rasterized, not selectable |
| **Electron `webContents.printToPDF`** | Native | Chromium does shaping | Includes chrome, no programmatic control |

**Recommendation**: **pdf-lib + harfbuzzjs** for programmatic PDF generation with shaped Arabic. Subset Noto Sans Arabic per document.

### For PDF Import (DS-2, PDF.js)

**Known Issue**: PDF.js Issue #22433 — BiDi combining marks (CGJ, fatha) swapped in text layer.

**Mitigation**:
- Use PDF.js `getTextContent()` with `disableCombineTextItems: false`
- Post-process text items with `bidi-shaper` to reorder
- For search (WS-7): index both logical and visual order
- For annotation: overlay OnePillar items (not PDF modification)

---

## Font Strategy

### Bundled Fonts (OFL License)

| Font | Scripts | Styles | Size (Variable WOFF2) | Use Case |
|---|---|---|---|---|
| **Noto Sans Arabic** | Arabic, Syriac, Thaana | Variable (wght 100-900) | ~180KB | Primary Arabic UI, documents, export |
| **Inter** | Latin, Cyrillic, Greek | Variable (wght 100-900, slnt) | ~150KB | Primary Latin UI, code, numbers |
| **Noto Sans** | Fallback (CJK, etc.) | Variable | ~200KB | Fallback only |

**Total bundle**: ~530KB compressed (WOFF2). Acceptable for installer.

### Font Loading Strategy

```typescript
// Preload in main process, pass to renderer via IPC
const fonts = {
  'Noto Sans Arabic': await readFile('fonts/NotoSansArabic-VariableFont_wght.woff2'),
  'Inter': await readFile('fonts/Inter-VariableFont_wght,slnt.woff2'),
};
// In renderer: FontFace API
const notoFace = new FontFace('Noto Sans Arabic', notoBuffer);
await notoFace.load();
document.fonts.add(notoFace);
```

### Subsetting for Export

- **SVG**: Embed full variable font (WOFF2) via `@font-face` — ~180KB per file
- **PDF**: Subset per document using `fontkit` + `harfbuzzjs` — only used glyphs
- **PNG**: Rasterized — no font needed

---

## Integration Points

### 1. Sticky Notes (OB-1) & Text Blocks (OB-2)
- Input: `contentEditable` or `<textarea>` with `dir="auto"`
- On blur: shape text → store glyph runs + visual string
- Render: Canvas `fillText` per run with explicit `x` advances

### 2. Rich Text Documents (DS-1, Tiptap)
- Tiptap supports `direction` attribute on blocks
- Custom extension: `ArabicShaper` marks paragraphs RTL/LTR
- On export: shape per block

### 3. Table Cells (PL-3)
- Per-cell direction detection
- Shape on edit commit

### 4. Connector Labels (DG-2)
- Short text — shape on create/edit
- Position at `labelPosition` along path

### 5. Mind Map Nodes (DG-4)
- Same as sticky notes

### 6. Search (WS-7)
- Index logical order (storage)
- Query: shape search term → match visual runs
- Highlight: map visual match → logical range

---

## M0 Validation Tests

| Test | Method | Pass Criteria |
|---|---|---|
| Pure Arabic shaping | "مرحبا بالعالم" in sticky | Correct joining, diacritics |
| Mixed Arabic/English | "مرحبا Hello عالم" | Visual order per UAX#9 |
| Numbers in Arabic | "العدد ١٢٣ والعدد 456" | Numbers LTR, Arabic RTL |
| Punctuation | "مرحبا! كيف حالك؟" | Exclamation/question RTL |
| Nested parentheses | "(مرحبا (عالم))" | Correct nesting |
| Canvas render | 100 mixed sticky notes | No layout shift, correct cursor |
| SVG export | Board with Arabic → SVG | Text selectable, correct visual |
| PDF export | Board with Arabic → PDF | Text selectable, correct visual |
| PDF import | Arabic PDF → text layer | Search finds logical text |
| Cursor movement | Arrow keys in mixed text | Logical (not visual) movement |
| Selection | Drag-select mixed text | Highlights logical range |

---

## Dependencies

| Package | Version | License | Purpose |
|---|---|---|---|
| `bidi-shaper` | latest | MIT | BiDi algorithm (UAX#9) |
| `harfbuzzjs` | latest | MIT | Arabic shaping (WASM) |
| `fontkit` | latest | MIT | Font subsetting for PDF |
| `pdf-lib` | latest | MIT | PDF generation |
| `@pdf-lib/fontkit` | latest | MIT | pdf-lib font plugin |

---

## Risk Assessment

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| WASM load blocks UI | Medium | High | Load in background Worker; show skeleton |
| harfbuzzjs WASM size | Low | Medium | ~200KB gzipped; acceptable |
| PDF.js BiDi bug unfixed | High | Medium | Overlay annotations, don't rely on text layer |
| SVG `<textPath>` bug | Medium | Low | Avoid `<textPath>` for Arabic labels |
| Font licensing | Rare | Critical | OFL verified; no proprietary fonts |
| Performance shaping 5k nodes | Medium | High | Cache shaped runs; invalidate on edit only |

---

## Decision

**Proceed with**: `bidi-shaper` (BiDi) + `harfbuzzjs` (shaping) + bundled Noto Sans Arabic Variable + Inter Variable.

**M0 Prototype**: Implement shaping pipeline in Web Worker, integrate with React Flow custom nodes for sticky/text, validate all export paths.

**ADR Reference**: ADR-0006 (Arabic/RTL Architecture)