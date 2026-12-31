# M0 Prototype: Arabic Editing & RTL Validation

Version: 1.0
Date: 2026-12-31

---

## Objective

Validate that the Arabic/RTL pipeline works correctly across all text-bearing components and export formats:
- Correct shaping (ligatures, diacritics, contextual forms)
- Correct BiDi reordering (UAX #9)
- Correct cursor/selection behavior
- Correct export (PNG, SVG, PDF)

---

## Prototype Scope

**In Scope**:
- BiDi algorithm (bidi-shaper)
- Arabic shaping (harfbuzzjs WASM)
- Font loading (Noto Sans Arabic Variable + Inter Variable)
- Sticky notes, text blocks, documents, table cells, connector labels, mind map nodes
- Canvas rendering (React Flow nodes)
- SVG export
- PDF export (pdf-lib + harfbuzzjs)
- PNG export (Canvas 2D)
- Input handling (contentEditable, textarea)

**Out of Scope**:
- PDF.js import text layer (separate prototype)
- Full Tiptap editor integration (R4)
- Collaborative editing (excluded)

---

## Technical Approach

### 1. Font Loading

```typescript
// FontFace API loading in renderer
const FONT_FACES = [
  { 
    family: 'Noto Sans Arabic Variable', 
    url: 'fonts/NotoSansArabic-VariableFont_wght.woff2',
    weight: '100 900'
  },
  { 
    family: 'Inter Variable', 
    url: 'fonts/Inter-VariableFont_wght,slnt.woff2',
    weight: '100 900',
    style: 'normal oblique -10deg 0deg'
  },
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
  await document.fonts.ready;
}
```

### 2. Shaping Pipeline (Web Worker)

```typescript
// Worker: shape-worker.ts
import { BidiShaper } from 'bidi-shaper';
import { HarfBuzz } from 'harfbuzzjs';

const shaper = new BidiShaper();
let hb: HarfBuzz;

async function initHarfBuzz() {
  hb = await HarfBuzz.init();
}

async function shapeText(payload: ShapePayload): Promise<ShapedResult> {
  const { text, direction, fontFamily, fontSize, cacheKey } = payload;
  
  // 1. BiDi reordering
  const visualRuns = shaper.shape(text, { 
    baseDir: direction === 'rtl' ? 'rtl' : 'ltr' 
  });
  
  // 2. HarfBuzz shaping per run
  const shapedRuns = await Promise.all(visualRuns.map(async (run) => {
    const buffer = hb.createBuffer();
    buffer.addUtf8(run.text);
    buffer.setDirection(run.dir === 'rtl' ? 'RTL' : 'LTR');
    buffer.setScript('Arab'); // or 'Latn' for Latin
    
    const font = hb.loadFont(fontFamily); // Cached
    hb.shape(font, buffer);
    
    const glyphInfos = buffer.getGlyphInfos();
    const glyphPositions = buffer.getGlyphPositions();
    
    return {
      text: run.text,
      dir: run.dir,
      glyphs: glyphInfos.map((info, i) => ({
        id: info.codepoint,
        xAdvance: glyphPositions[i].xAdvance / 65536 * fontSize,
        yAdvance: glyphPositions[i].yAdvance / 65536 * fontSize,
        xOffset: glyphPositions[i].xOffset / 65536 * fontSize,
        yOffset: glyphPositions[i].yOffset / 65536 * fontSize,
        cluster: info.cluster,
      })),
      advances: glyphPositions.map(p => p.xAdvance / 65536 * fontSize),
    };
  }));
  
  return { runs: shapedRuns, cacheKey };
}

self.onmessage = async (e) => {
  if (e.data.type === 'init') {
    await initHarfBuzz();
    self.postMessage({ type: 'ready' });
  } else if (e.data.type === 'shape') {
    const result = await shapeText(e.data.payload);
    self.postMessage({ type: 'shaped', payload: result });
  }
};
```

### 3. Renderer Integration

```typescript
// React hook for shaped text
function useShapedText(text: string, direction: 'rtl' | 'ltr' | 'auto', fontSize: number) {
  const [shaped, setShaped] = useState<ShapedRun[]>([]);
  
  useEffect(() => {
    const cacheKey = hash(`${text}|${direction}|${fontSize}`);
    const cached = shapeCache.get(cacheKey);
    if (cached) {
      setShaped(cached);
      return;
    }
    
    shapeWorker.postMessage({ type: 'shape', payload: { text, direction, fontSize, cacheKey } });
    
    const handler = (e: MessageEvent) => {
      if (e.data.type === 'shaped' && e.data.payload.cacheKey === cacheKey) {
        setShaped(e.data.payload.runs);
        shapeCache.set(cacheKey, e.data.payload.runs);
        shapeWorker.removeEventListener('message', handler);
      }
    };
    shapeWorker.addEventListener('message', handler);
  }, [text, direction, fontSize]);
  
  return shaped;
}
```

### 4. Canvas Rendering (React Flow Node)

```typescript
// StickyNoteNode.tsx
function StickyNoteNode({ data }: NodeProps<StickyContent>) {
  const shaped = useShapedText(data.text, 'auto', 16);
  const dir = detectDirection(data.text); // 'rtl' | 'ltr'
  
  return (
    <div 
      className="sticky-node"
      style={{ 
        backgroundColor: data.color,
        direction: dir,
        fontFamily: dir === 'rtl' ? 'Noto Sans Arabic Variable' : 'Inter Variable',
      }}
    >
      <ShapedTextRenderer runs={shaped} />
    </div>
  );
}

function ShapedTextRenderer({ runs }: { runs: ShapedRun[] }) {
  return (
    <div style={{ display: 'inline-flex', flexDirection: 'row' }}>
      {runs.map((run, i) => (
        <div key={i} style={{ 
          direction: run.dir === 'rtl' ? 'rtl' : 'ltr',
          fontFamily: run.dir === 'rtl' ? 'Noto Sans Arabic Variable' : 'Inter Variable',
          unicodeBidi: 'bidi-override',
        }}>
          {run.glyphs.map((glyph, j) => (
            <span 
              key={j} 
              style={{ 
                display: 'inline-block',
                transform: `translate(${glyph.xOffset}px, ${glyph.yOffset}px)`,
              }}
            >
              {String.fromCodePoint(glyph.id)}
            </span>
          ))}
        </div>
      ))}
    </div>
  );
}
```

### 5. Export Pipeline

#### SVG Export

```typescript
async function exportToSVG(board: Board): Promise<string> {
  // 1. Compute layout (shared with PNG/PDF)
  const layout = computeExportLayout(board);
  
  // 2. Generate SVG with embedded fonts
  const svg = `
    <svg xmlns="http://www.w3.org/2000/svg" width="${layout.width}" height="${layout.height}">
      <defs>
        <style>
          @font-face {
            font-family: 'Noto Sans Arabic Variable';
            src: url('data:font/woff2;base64,${notoBase64}') format('woff2');
          }
          @font-face {
            font-family: 'Inter Variable';
            src: url('data:font/woff2;base64,${interBase64}') format('woff2');
          }
        </style>
      </defs>
      ${layout.items.map(item => renderItemToSVG(item)).join('')}
      ${layout.connectors.map(conn => renderConnectorToSVG(conn)).join('')}
    </svg>
  `;
  
  return svg;
}

function renderItemToSVG(item: Item): string {
  if (item.type === 'sticky' || item.type === 'text') {
    const shaped = shapeCache.get(item.content.text) || await shapeText(item.content.text);
    const dir = detectDirection(item.content.text);
    
    return `
      <g transform="translate(${item.x}, ${item.y})">
        <rect width="${item.width}" height="${item.height}" fill="${item.style.backgroundColor}"/>
        <text x="8" y="20" font-family="${dir === 'rtl' ? 'Noto Sans Arabic Variable' : 'Inter Variable'}" 
              font-size="16" direction="${dir}" dominant-baseline="hanging">
          ${shapedToSVGText(shaped)}
        </text>
      </g>
    `;
  }
  // ... other types
}
```

#### PDF Export (pdf-lib + harfbuzzjs)

```typescript
async function exportToPDF(board: Board): Promise<Uint8Array> {
  const pdfDoc = await PDFDocument.create();
  
  // Embed font subsets
  const notoFont = await pdfDoc.embedFont(await subsetFont('Noto Sans Arabic', board));
  const interFont = await pdfDoc.embedFont(await subsetFont('Inter', board));
  
  const page = pdfDoc.addPage([layout.width, layout.height]);
  
  for (const item of layout.items) {
    if (item.type === 'sticky' || item.type === 'text') {
      const shaped = await shapeText(item.content.text);
      const dir = detectDirection(item.content.text);
      
      // Draw glyph by glyph for precise positioning
      for (const run of shaped.runs) {
        const font = run.dir === 'rtl' ? notoFont : interFont;
        const glyphIds = run.glyphs.map(g => g.id);
        const positions = run.glyphs.map(g => ({ x: g.xAdvance, y: 0 }));
        
        page.drawGlyphs({
          font,
          glyphs: glyphIds,
          positions,
          fontSize: 16,
          x: item.x,
          y: layout.height - item.y - item.height, // PDF coordinates bottom-up
        });
      }
    }
    // ... shapes, images, connectors
  }
  
  return pdfDoc.save();
}
```

#### PNG Export (Canvas 2D)

```typescript
async function exportToPNG(board: Board, dpi = 150): Promise<Blob> {
  const scale = dpi / 72;
  const canvas = document.createElement('canvas');
  canvas.width = layout.width * scale;
  canvas.height = layout.height * scale;
  const ctx = canvas.getContext('2d')!;
  ctx.scale(scale, scale);
  
  // Draw background
  ctx.fillStyle = '#f5f4f2';
  ctx.fillRect(0, 0, layout.width, layout.height);
  
  // Draw items with shaped text
  for (const item of layout.items) {
    if (item.type === 'sticky' || item.type === 'text') {
      const shaped = await shapeText(item.content.text);
      const dir = detectDirection(item.content.text);
      
      ctx.fillStyle = item.style.backgroundColor;
      ctx.fillRect(item.x, item.y, item.width, item.height);
      
      ctx.font = '16px "Noto Sans Arabic Variable", "Inter Variable"';
      ctx.direction = dir;
      ctx.textBaseline = 'hanging';
      
      for (const run of shaped.runs) {
        let x = item.x + 8;
        for (const glyph of run.glyphs) {
          ctx.fillText(String.fromCodePoint(glyph.id), x, item.y + 8);
          x += glyph.xAdvance;
        }
      }
    }
    // ... connectors, shapes
  }
  
  return new Promise(resolve => canvas.toBlob(blob => resolve(blob!), 'image/png'));
}
```

---

## Test Matrix

### 27 Test Cases (All Must Pass)

| # | Input | Context | Expected Visual |
|---|---|---|---|
| 1 | "مرحبا بالعالم" | Sticky | Correct joining, diacritics |
| 2 | "Hello World" | Sticky | LTR, normal |
| 3 | "مرحبا Hello عالم" | Sticky | RTL runs, LTR runs, correct order |
| 4 | "العدد ١٢٣ والعدد 456" | Sticky | Arabic-Indic numbers RTL, ASCII LTR |
| 5 | "مرحبا! كيف حالك؟" | Sticky | Punctuation RTL |
| 6 | "(مرحبا (عالم))" | Sticky | Nested parentheses correct |
| 7 | "مرحبا" | Text Block | Same as sticky |
| 8 | "Hello" | Text Block | LTR |
| 9 | Mixed paragraph | Document (Tiptap) | Block-level direction |
| 10 | Arabic cell | Table | RTL in cell |
| 11 | Mixed cell | Table | Correct order |
| 12 | "مرحبا" | Connector Label | RTL label |
| 13 | "مرحبا" | Mind Map Node | RTL node |
| 14 | Cursor movement | All | Logical (not visual) |
| 15 | Selection | All | Highlights logical range |
| 16 | Export PNG | All | Pixel-perfect vs canvas |
| 17 | Export SVG | All | Selectable, correct |
| 18 | Export PDF | All | Selectable, correct |
| 19 | Numbers in Arabic | All | Arabic-Indic or ASCII per context |
| 20 | Diacritics positioning | All | Shadda+fatha correct |
| 21 | Ligatures (lam-alef) | All | Correct glyph |
| 22 | Kashida justification | Document | Stretching works |
| 23 | Mixed list | Document | Bullet RTL, content correct |
| 24 | Code block | Document | LTR, monospace |
| 25 | Quote block | Document | RTL quote |
| 26 | Heading | Document | RTL heading |
| 27 | Empty/whitespace | All | No crash |

---

## Validation Steps

### Step 1: Unit Tests (Shaping Pipeline)
```bash
npm test -- --testPathPattern=arabic-shaping
```
- BiDi reordering matches reference implementation
- HarfBuzz output matches expected glyph sequences
- Cache hit/miss behavior correct

### Step 2: Component Tests (React)
```bash
npm test -- --testPathPattern=sticky-note|text-block|document
```
- Sticky note renders shaped text
- Direction detection works
- Font fallback works

### Step 3: Visual Regression (Export)
```bash
npm run test:visual -- --testPathPattern=export
```
- PNG/SVG/PDF outputs match reference images
- Text selectable in SVG/PDF
- Fonts embedded correctly

### Step 4: Manual QA (Interactive)
- Type Arabic in sticky note → correct shaping
- Type mixed → correct visual order
- Arrow keys → logical cursor movement
- Selection drag → logical highlight
- Copy/paste → preserves logical order

---

## Performance Requirements

| Metric | Target |
|---|---|
| First shape (cold) | < 200ms (WASM load + first run) |
| Subsequent shapes (cached) | < 5ms |
| 100 concurrent sticky notes | < 50ms total |
| Export 5k objects with Arabic | < 5s |

---

## Risk Mitigation

| Risk | Mitigation |
|---|---|
| harfbuzzjs WASM fails to load | Fallback: Canvas 2D with `direction` CSS (limited shaping) |
| BiDi algorithm edge cases | Use `bidi-shaper` reference implementation, test against ICU |
| Font missing glyphs | Bundled Noto Sans Arabic covers all Arabic Unicode blocks |
| SVG `<textPath>` bug | Avoid `<textPath>` for Arabic labels (use positioned `<text>`) |
| PDF.js BiDi bug | Overlay annotations, don't rely on PDF.js text layer |

---

## Success Criteria

- [ ] All 27 test cases pass
- [ ] Visual regression: 0 pixel diff vs reference
- [ ] Performance: first shape < 200ms, cached < 5ms
- [ ] Memory: shaping cache < 50MB at 5k objects
- [ ] No console errors/warnings
- [ ] Works in both light/dark themes
- [ ] Works with system font scaling (200%)

---

## Timeline

| Week | Deliverable |
|---|---|
| 1 | Font loading, BiDi + HarfBuzz worker, basic sticky note |
| 2 | All text components (text, document, table, labels, mind map) |
| 3 | Export pipeline (PNG, SVG, PDF) |
| 4 | Visual regression tests, performance benchmarks, QA |

---

## Dependencies

| Package | Version | Purpose |
|---|---|---|
| `bidi-shaper` | latest | BiDi algorithm (UAX #9) |
| `harfbuzzjs` | latest | Arabic shaping (WASM) |
| `pdf-lib` | latest | PDF generation |
| `@pdf-lib/fontkit` | latest | Font subsetting |
| `fontkit` | latest | Font manipulation |

---

## Output

Report: `m0-arabic-editing-report.md` with:
- Test results matrix
- Visual regression screenshots
- Performance numbers
- Known issues/limitations
- Go/No-go for production pipeline