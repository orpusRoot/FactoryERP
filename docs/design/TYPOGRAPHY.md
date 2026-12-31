# Typography — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Font Families

### Latin: Inter Variable

- **Source**: Google Fonts (OFL)
- **Axes**: `wght` 100–900, `slnt` -10–0
- **Subset**: Latin, Latin-Extended, Cyrillic, Greek
- **Why**: Excellent readability at small sizes, variable font performance, neutral professional character

### Arabic: Noto Sans Arabic Variable

- **Source**: Google Fonts (OFL)
- **Axes**: `wght` 100–900
- **Subset**: Arabic, Syriac, Thaana
- **Why**: Complete glyph coverage, proper shaping support, harmonizes with Inter

### Monospace: JetBrains Mono Variable

- **Source**: JetBrains (OFL)
- **Axes**: `wght` 100–800
- **Subset**: Latin, Cyrillic
- **Why**: Code ligatures, clear glyphs, variable weight

---

## Font Loading Strategy

```typescript
// main/preload/fonts.ts
const FONT_FACES = [
  { family: 'Inter Variable', url: 'fonts/Inter-VariableFont_wght,slnt.woff2', weight: '100 900', style: 'normal oblique -10deg 0deg' },
  { family: 'Noto Sans Arabic Variable', url: 'fonts/NotoSansArabic-VariableFont_wght.woff2', weight: '100 900', style: 'normal' },
  { family: 'JetBrains Mono Variable', url: 'fonts/JetBrainsMono-VariableFont_wght.woff2', weight: '100 800', style: 'normal' },
];

async function loadFonts(): Promise<void> {
  for (const font of FONT_FACES) {
    const response = await fetch(font.url);
    const buffer = await response.arrayBuffer();
    const face = new FontFace(font.family, buffer, {
      weight: font.weight,
      style: font.style,
      display: 'swap',
    });
    await face.load();
    document.fonts.add(face);
  }
  
  // Wait for Arabic shaping readiness
  await document.fonts.ready;
}
```

---

## Type Scale

### Base: 16px (1rem)

| Token | Size | Line Height | Weight | Arabic Line Height | Use |
|---|---|---|---|---|---|
| `xs` | 12px (0.75rem) | 1.4 | 400 | 1.5 | Captions, labels, badges |
| `sm` | 14px (0.875rem) | 1.5 | 400 | 1.6 | Inputs, secondary body, toolbar |
| `base` | 16px (1rem) | 1.6 | 400 | 1.7 | Primary body text |
| `lg` | 20px (1.25rem) | 1.5 | 400 | 1.6 | Sticky notes, emphasis |
| `xl` | 24px (1.5rem) | 1.4 | 500 | 1.5 | H3, card titles |
| `2xl` | 32px (2rem) | 1.3 | 600 | 1.4 | H2, section headers |
| `3xl` | 48px (3rem) | 1.2 | 700 | 1.3 | H1, page titles |

---

## Text Styles (Semantic)

```css
.text-caption {
  font-size: var(--text-xs);
  line-height: var(--line-height-normal);
  font-weight: var(--font-weight-normal);
}

.text-body-sm {
  font-size: var(--text-sm);
  line-height: var(--line-height-normal);
  font-weight: var(--font-weight-normal);
}

.text-body {
  font-size: var(--text-base);
  line-height: var(--line-height-relaxed);
  font-weight: var(--font-weight-normal);
}

.text-body-lg {
  font-size: var(--text-lg);
  line-height: var(--line-height-normal);
  font-weight: var(--font-weight-normal);
}

.text-h3 {
  font-size: var(--text-xl);
  line-height: var(--line-height-snug);
  font-weight: var(--font-weight-medium);
}

.text-h2 {
  font-size: var(--text-2xl);
  line-height: var(--line-height-snug);
  font-weight: var(--font-weight-semibold);
}

.text-h1 {
  font-size: var(--text-3xl);
  line-height: var(--line-height-tight);
  font-weight: var(--font-weight-bold);
}

.text-code {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  line-height: var(--line-height-normal);
}

.text-sticky {
  font-size: var(--text-lg);
  line-height: var(--line-height-normal);
  font-weight: var(--font-weight-normal);
}
```

---

## Arabic Typography Rules

### Font Selection

```css
/* Automatic font selection based on content */
[dir="rtl"], [lang="ar"] {
  font-family: var(--font-arabic), var(--font-sans);
  line-height: var(--line-height-arabic);
}

/* Mixed content: Unicode-range fallback */
@font-face {
  font-family: 'OnePillar Sans';
  src: local('Inter Variable');
  unicode-range: U+0000-00FF, U+0100-017F, U+0180-024F, U+2C60-2C7F, U+A720-A7FF;
}

@font-face {
  font-family: 'OnePillar Sans';
  src: local('Noto Sans Arabic Variable');
  unicode-range: U+0600-06FF, U+0750-077F, U+08A0-08FF, U+FB50-FDFF, U+FE70-FEFF;
}
```

### BiDi Handling

```css
/* Logical properties for RTL/LTR */
.text-logical {
  text-align: start;      /* Not left/right */
  margin-inline-start: 0; /* Not margin-left */
  padding-inline-end: 8px; /* Not padding-right */
}

/* Explicit direction for mixed content */
.dir-auto { direction: auto; }  /* Browser detects */
.dir-rtl  { direction: rtl; }
.dir-ltr  { direction: ltr; }
```

### Shaping Requirements

| Feature | Implementation |
|---|---|
| Contextual forms | HarfBuzz (harfbuzzjs WASM) |
| Ligatures (lam-alef) | HarfBuzz + font feature `liga` |
| Diacritic positioning | HarfBuzz + font feature `mark`, `mkmk` |
| Kashida justification | HarfBuzz + font feature `kash` |
| Number shaping | `font-variant-numeric: contextual` |

### Mixed Content Example

```
Input (logical): "مرحبا Hello عالم 123"
Visual (RTL paragraph): "مرحبا Hello عالم 123"
  - Arabic runs: RTL, shaped
  - English runs: LTR, unshaped
  - Numbers: LTR (always)
  - Punctuation: follows adjacent script
```

---

## Code Typography

```css
.code-inline {
  font-family: var(--font-mono);
  font-size: 0.9em;
  background: var(--color-bg-raised);
  padding: 0.125em 0.375em;
  border-radius: var(--radius-sm);
}

.code-block {
  font-family: var(--font-mono);
  font-size: var(--text-sm);
  line-height: var(--line-height-normal);
  background: var(--color-bg-surface);
  border: 1px solid var(--color-border-default);
  border-radius: var(--radius-md);
  padding: var(--space-4);
  overflow-x: auto;
  tab-size: 2;
}
```

---

## Responsive Typography

```css
/* Fluid scaling for very large screens */
@media (min-width: 1920px) {
  :root {
    --text-base: 1.125rem;  /* 18px */
    --text-lg: 1.375rem;    /* 22px */
  }
}

/* Compact mode for dense UIs */
[data-density="comfortable"] {
  --text-base: 1rem;
  --text-lg: 1.25rem;
}
```

---

## Export Considerations

### SVG Export

```xml
<!-- Embed fonts as WOFF2 base64 -->
<style>
@font-face {
  font-family: 'Inter Variable';
  src: url('data:font/woff2;base64,...') format('woff2');
}
@font-face {
  font-family: 'Noto Sans Arabic Variable';
  src: url('data:font/woff2;base64,...') format('woff2');
}
</style>

<text font-family="Noto Sans Arabic Variable" direction="rtl" ...>
```

### PDF Export

- Subset fonts per document (fontkit)
- Embed only used glyphs
- Include OpenType features for Arabic

### PNG Export

- Rasterized at target DPI
- No font embedding needed
- HarfBuzz shaping → Canvas drawText

---

## Testing Checklist

| Test | Method | Pass Criteria |
|---|---|---|
| Arabic shaping | "مرحبا بالعالم" in sticky | Correct joining, diacritics |
| Mixed RTL/LTR | "مرحبا Hello عالم" | Visual order per UAX#9 |
| Numbers in Arabic | "العدد ١٢٣ والعدد 456" | Numbers LTR |
| Punctuation | "مرحبا! كيف حالك؟" | Exclamation RTL |
| Nested parentheses | "(مرحبا (عالم))" | Correct nesting |
| Cursor movement | Arrow keys in mixed | Logical (not visual) |
| Selection | Drag-select mixed | Highlights logical range |
| Line breaking | Long Arabic paragraph | No mid-word breaks |
| Font fallback | Missing glyph | Falls to Noto Sans |
| Export SVG | Arabic text → SVG | Selectable, correct |
| Export PDF | Arabic text → PDF | Selectable, correct |
| Export PNG | Arabic text → PNG | Pixel-perfect |

---

## Implementation Notes

1. **Font files**: Bundled in `extraResources` (electron-builder), loaded via `FontFace` API
2. **Shaping**: `harfbuzzjs` in Web Worker, caches shaped runs
3. **BiDi**: `bidi-shaper` for logical→visual reordering
4. **CSS**: Logical properties throughout (`margin-inline-start`, etc.)
5. **Tiptap**: Custom extensions for RTL blocks, Arabic text styles