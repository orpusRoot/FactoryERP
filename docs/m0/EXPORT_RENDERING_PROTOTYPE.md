# M0 Prototype: Export Rendering Validation

Version: 1.0
Date: 2026-12-31

---

## Objective

Validate that the export pipeline correctly renders all object types to PNG, SVG, and PDF with:
- Visual fidelity matching canvas
- Correct Arabic RTL rendering
- Selectable text in SVG/PDF
- Font embedding
- Performance within targets

---

## Prototype Scope

**In Scope**:
- Shared layout computation
- PNG export (Canvas 2D, multiple DPI)
- SVG export (Vector, embedded fonts)
- PDF export (pdf-lib, glyph positioning, font subsets)
- All object types (sticky, shape, text, frame, image, PDF, document, freehand, connector, mind map)
- Arabic text in all formats
- Visual regression testing

**Out of Scope**:
- Export dialog UI
- Batch export
- .lboard export (separate)
- Presentation mode export (separate)

---

## Technical Approach

### 1. Shared Layout Engine

```typescript
// export/layout-engine.ts
interface ExportLayout {
  width: number;
  height: number;
  items: ExportItem[];
  connectors: ExportConnector[];
  frames: ExportFrame[];
  backgroundColor: string;
  scale: number;
}

interface ExportItem {
  id: string;
  type: ItemType;
  x: number;
  y: number;
  width: number;
  height: number;
  rotation: number;
  zIndex: number;
  style: ItemStyle;
  content: ItemContent;
  shapedText?: ShapedRun[]; // Pre-computed for text items
}

interface ExportConnector {
  id: string;
  source: { x: number; y: number; anchor: AnchorPoint };
  target: { x: number; y: number; anchor: AnchorPoint };
  pathType: 'straight' | 'elbow' | 'curved';
  waypoints: Point[];
  style: ConnectorStyle;
  label?: { text: string; position: number; shapedText: ShapedRun[] };
}

function computeExportLayout(
  board: Board,
  scope: 'selection' | 'frame' | 'board',
  scopeId?: string,
  dpi = 150
): ExportLayout {
  // 1. Determine bounds
  let items = board.items.filter(i => i.isVisible);
  let connectors = board.connectors;
  
  if (scope === 'selection') {
    const selectedIds = getSelectionIds();
    items = items.filter(i => selectedIds.has(i.id));
    connectors = connectors.filter(c => 
      selectedIds.has(c.sourceItemId) && selectedIds.has(c.targetItemId)
    );
  } else if (scope === 'frame') {
    const frame = board.items.find(i => i.id === scopeId && i.type === 'frame');
    const contentIds = getFrameContentIds(frame);
    items = items.filter(i => contentIds.has(i.id));
    connectors = connectors.filter(c =>
      contentIds.has(c.sourceItemId) && contentIds.has(c.targetItemId)
    );
  }
  
  // 2. Calculate bounds with padding
  const bounds = calculateBounds(items, 50); // 50px padding
  
  // 3. Transform to export coordinates (origin at top-left)
  const scale = dpi / 72;
  const exportItems = items.map(item => ({
    ...item,
    x: (item.x - bounds.x) * scale,
    y: (item.y - bounds.y) * scale,
    width: item.width * scale,
    height: item.height * scale,
    shapedText: item.content.text ? shapeCache.get(item.content.text) : undefined,
  }));
  
  const exportConnectors = connectors.map(conn => ({
    ...conn,
    source: transformAnchor(conn.source, bounds, scale),
    target: transformAnchor(conn.target, bounds, scale),
    waypoints: conn.waypoints.map(p => transformPoint(p, bounds, scale)),
    label: conn.label ? {
      ...conn.label,
      shapedText: shapeCache.get(conn.label.text),
    } : undefined,
  }));
  
  return {
    width: bounds.width * scale,
    height: bounds.height * scale,
    items: exportItems,
    connectors: exportConnectors,
    frames: [], // For frame export, include frame objects
    backgroundColor: board.style.backgroundColor,
    scale,
  };
}
```

### 2. PNG Export (Canvas 2D)

```typescript
// export/png-exporter.ts
async function exportToPNG(layout: ExportLayout, dpi = 150): Promise<Blob> {
  const canvas = document.createElement('canvas');
  canvas.width = layout.width;
  canvas.height = layout.height;
  const ctx = canvas.getContext('2d')!;
  
  // High DPI scaling already applied in layout
  ctx.scale(1, 1);
  
  // Background
  ctx.fillStyle = layout.backgroundColor;
  ctx.fillRect(0, 0, layout.width, layout.height);
  
  // Grid (optional)
  if (shouldDrawGrid) drawGrid(ctx, layout);
  
  // Sort by z-index
  const sortedItems = [...layout.items].sort((a, b) => a.zIndex - b.zIndex);
  const sortedConnectors = [...layout.connectors].sort((a, b) => a.zIndex - b.zIndex);
  
  // Draw connectors first (behind items)
  for (const conn of sortedConnectors) {
    drawConnector(ctx, conn, layout.scale);
  }
  
  // Draw items
  for (const item of sortedItems) {
    await drawItem(ctx, item, layout.scale);
  }
  
  // Selection overlay (if exporting selection)
  if (exportingSelection) drawSelectionOverlay(ctx, layout);
  
  return new Promise(resolve => {
    canvas.toBlob(blob => resolve(blob!), 'image/png', 1.0);
  });
}

function drawConnector(ctx: CanvasRenderingContext2D, conn: ExportConnector, scale: number): void {
  ctx.beginPath();
  ctx.strokeStyle = conn.style.strokeColor || '#6a6a8a';
  ctx.lineWidth = (conn.style.strokeWidth || 2) * scale;
  ctx.setLineDash(getDashPattern(conn.style.strokeStyle));
  
  // Path
  if (conn.pathType === 'straight') {
    ctx.moveTo(conn.source.x, conn.source.y);
    ctx.lineTo(conn.target.x, conn.target.y);
  } else if (conn.pathType === 'elbow') {
    drawElbowPath(ctx, conn.source, conn.target, conn.waypoints);
  } else if (conn.pathType === 'curved') {
    drawCurvedPath(ctx, conn.source, conn.target, conn.waypoints);
  }
  
  ctx.stroke();
  
  // Arrowheads
  drawArrowhead(ctx, conn.target, conn.style.targetArrowhead, ctx.strokeStyle, scale);
  drawArrowhead(ctx, conn.source, conn.style.sourceArrowhead, ctx.strokeStyle, scale, true);
  
  // Label
  if (conn.label) {
    drawConnectorLabel(ctx, conn.label, scale);
  }
}

async function drawItem(ctx: CanvasRenderingContext2D, item: ExportItem, scale: number): Promise<void> {
  ctx.save();
  ctx.translate(item.x, item.y);
  ctx.rotate(item.rotation * Math.PI / 180);
  
  switch (item.type) {
    case 'sticky':
      drawStickyNote(ctx, item, scale);
      break;
    case 'shape':
      drawShape(ctx, item, scale);
      break;
    case 'text':
      drawTextBlock(ctx, item, scale);
      break;
    case 'frame':
      drawFrame(ctx, item, scale);
      break;
    case 'image':
      await drawImage(ctx, item, scale);
      break;
    case 'pdf':
      await drawPDFPage(ctx, item, scale);
      break;
    case 'document':
      await drawDocument(ctx, item, scale);
      break;
    case 'freehand':
      drawFreehand(ctx, item, scale);
      break;
    case 'mindmap':
      drawMindMapNode(ctx, item, scale);
      break;
  }
  
  ctx.restore();
}

function drawStickyNote(ctx: CanvasRenderingContext2D, item: ExportItem, scale: number): void {
  // Background
  ctx.fillStyle = item.style.backgroundColor || '#fff8d6';
  ctx.fillRect(0, 0, item.width, item.height);
  
  // Border (subtle)
  ctx.strokeStyle = 'rgba(0,0,0,0.1)';
  ctx.lineWidth = 1 * scale;
  ctx.strokeRect(0, 0, item.width, item.height);
  
  // Text
  if (item.shapedText) {
    drawShapedText(ctx, item.shapedText, 8 * scale, 8 * scale, item.width - 16 * scale);
  } else {
    // Fallback
    ctx.font = '16px "Inter Variable"';
    ctx.fillStyle = '#1a1a2e';
    ctx.textBaseline = 'hanging';
    ctx.fillText(item.content.text, 8 * scale, 8 * scale, item.width - 16 * scale);
  }
}

function drawShapedText(
  ctx: CanvasRenderingContext2D, 
  runs: ShapedRun[], 
  x: number, 
  y: number, 
  maxWidth: number
): void {
  for (const run of runs) {
    ctx.font = `16px "${run.dir === 'rtl' ? 'Noto Sans Arabic Variable' : 'Inter Variable'}"`;
    ctx.direction = run.dir === 'rtl' ? 'rtl' : 'ltr';
    ctx.textBaseline = 'hanging';
    
    let cursorX = x;
    if (run.dir === 'rtl') {
      // For RTL, start from right
      const totalWidth = run.glyphs.reduce((sum, g) => sum + g.xAdvance, 0);
      cursorX = x + maxWidth - totalWidth;
    }
    
    for (const glyph of run.glyphs) {
      if (cursorX + glyph.xAdvance > x + maxWidth) break; // Clamp
      ctx.fillText(String.fromCodePoint(glyph.id), cursorX + glyph.xOffset, y + glyph.yOffset);
      cursorX += glyph.xAdvance;
    }
    
    y += 20; // Line height
  }
}
```

### 3. SVG Export

```typescript
// export/svg-exporter.ts
async function exportToSVG(layout: ExportLayout): Promise<string> {
  const notoBase64 = await readFontBase64('NotoSansArabic-VariableFont_wght.woff2');
  const interBase64 = await readFontBase64('Inter-VariableFont_wght,slnt.woff2');
  
  const svgParts: string[] = [
    `<svg xmlns="http://www.w3.org/2000/svg" width="${layout.width}" height="${layout.height}" viewBox="0 0 ${layout.width} ${layout.height}">`,
    `<defs>`,
    `<style><![CDATA[`,
    `@font-face { font-family: 'Noto Sans Arabic Variable'; src: url('data:font/woff2;base64,${notoBase64}') format('woff2'); font-weight: 100 900; }`,
    `@font-face { font-family: 'Inter Variable'; src: url('data:font/woff2;base64,${interBase64}') format('woff2'); font-weight: 100 900; font-style: normal oblique -10deg 0deg; }`,
    `]]></style>`,
    `</defs>`,
    `<rect width="100%" height="100%" fill="${layout.backgroundColor}"/>`,
  ];
  
  // Grid
  if (shouldDrawGrid) svgParts.push(renderGridSVG(layout));
  
  // Connectors
  for (const conn of layout.connectors.sort((a, b) => a.zIndex - b.zIndex)) {
    svgParts.push(renderConnectorSVG(conn, layout.scale));
  }
  
  // Items
  for (const item of layout.items.sort((a, b) => a.zIndex - b.zIndex)) {
    svgParts.push(await renderItemSVG(item, layout.scale));
  }
  
  svgParts.push('</svg>');
  
  return svgParts.join('\n');
}

function renderItemSVG(item: ExportItem, scale: number): string {
  const transform = `translate(${item.x}, ${item.y}) rotate(${item.rotation})`;
  
  switch (item.type) {
    case 'sticky':
      return `
        <g transform="${transform}">
          <rect x="0" y="0" width="${item.width}" height="${item.height}" fill="${item.style.backgroundColor}" stroke="rgba(0,0,0,0.1)" stroke-width="${1*scale}"/>
          <text x="8" y="20" font-family="${detectDirection(item.content.text) === 'rtl' ? 'Noto Sans Arabic Variable' : 'Inter Variable'}" font-size="16" fill="#1a1a2e" direction="${detectDirection(item.content.text)}" dominant-baseline="hanging">
            ${escapeXML(item.content.text)}
          </text>
        </g>
      `;
    case 'shape':
      return renderShapeSVG(item, scale);
    case 'text':
      return renderTextBlockSVG(item, scale);
    case 'frame':
      return renderFrameSVG(item, scale);
    case 'image':
      return `<image href="${item.content.dataUrl}" x="0" y="0" width="${item.width}" height="${item.height}"/>`;
    case 'document':
      return renderDocumentSVG(item, scale);
    case 'freehand':
      return renderFreehandSVG(item, scale);
    case 'mindmap':
      return renderMindMapSVG(item, scale);
    default:
      return '';
  }
}

function renderConnectorSVG(conn: ExportConnector, scale: number): string {
  const path = buildConnectorPath(conn);
  const strokeWidth = (conn.style.strokeWidth || 2) * scale;
  const strokeColor = conn.style.strokeColor || '#6a6a8a';
  const dashArray = getDashArray(conn.style.strokeStyle, scale);
  
  let svg = `<path d="${path}" stroke="${strokeColor}" stroke-width="${strokeWidth}" fill="none" stroke-linecap="round" stroke-linejoin="round"`;
  if (dashArray) svg += ` stroke-dasharray="${dashArray.join(',')}"`;
  svg += `/>`;
  
  // Arrowheads (markers)
  if (conn.style.targetArrowhead !== 'none') {
    svg += renderArrowheadMarker(conn.target, conn.style.targetArrowhead, strokeColor, scale, false);
  }
  if (conn.style.sourceArrowhead !== 'none') {
    svg += renderArrowheadMarker(conn.source, conn.style.sourceArrowhead, strokeColor, scale, true);
  }
  
  // Label
  if (conn.label) {
    svg += renderLabelSVG(conn.label, scale);
  }
  
  return svg;
}

function renderDocumentSVG(item: ExportItem, scale: number): string {
  // Convert Tiptap JSON to SVG
  // This is complex - for prototype, render as formatted text blocks
  const html = tiptapToHTML(item.content.jsonContent);
  return `
    <foreignObject x="0" y="0" width="${item.width}" height="${item.height}">
      <div xmlns="http://www.w3.org/1999/xhtml" style="font-family: 'Inter Variable', 'Noto Sans Arabic Variable'; width: 100%; height: 100%; padding: 8px; overflow: hidden;">
        ${html}
      </div>
    </foreignObject>
  `;
}
```

### 4. PDF Export (pdf-lib + harfbuzzjs)

```typescript
// export/pdf-exporter.ts
import { PDFDocument, rgb, StandardFonts } from 'pdf-lib';
import fontkit from '@pdf-lib/fontkit';

async function exportToPDF(layout: ExportLayout): Promise<Uint8Array> {
  const pdfDoc = await PDFDocument.create();
  pdfDoc.registerFontkit(fontkit);
  
  // Embed font subsets
  const notoFont = await pdfDoc.embedFont(await subsetFontForLayout('Noto Sans Arabic', layout));
  const interFont = await pdfDoc.embedFont(await subsetFontForLayout('Inter', layout));
  
  const page = pdfDoc.addPage([layout.width, layout.height]);
  
  // Background
  page.drawRectangle({
    x: 0, y: 0,
    width: layout.width,
    height: layout.height,
    color: rgb(...hexToRgb(layout.backgroundColor)),
  });
  
  // Sort by z-index (PDF draws in order)
  const sortedItems = [...layout.items].sort((a, b) => a.zIndex - b.zIndex);
  const sortedConnectors = [...layout.connectors].sort((a, b) => a.zIndex - b.zIndex);
  
  // Draw connectors
  for (const conn of sortedConnectors) {
    drawConnectorPDF(page, conn, layout.scale, interFont, notoFont);
  }
  
  // Draw items
  for (const item of sortedItems) {
    await drawItemPDF(page, item, layout.scale, interFont, notoFont);
  }
  
  // Add metadata
  pdfDoc.setTitle(layout.boardTitle || 'OnePillar Board');
  pdfDoc.setCreator('OnePillar');
  pdfDoc.setProducer('OnePillar Export');
  pdfDoc.setCreationDate(new Date());
  pdfDoc.setModificationDate(new Date());
  
  return pdfDoc.save({ useObjectStreams: false });
}

async function drawItemPDF(
  page: PDFPage, 
  item: ExportItem, 
  scale: number,
  interFont: PDFFont,
  notoFont: PDFFont
): Promise<void> {
  // PDF coordinates: bottom-left origin
  const pdfY = layout.height - item.y - item.height;
  
  page.save();
  page.translate(item.x, pdfY);
  page.rotate(item.rotation * Math.PI / 180);
  
  switch (item.type) {
    case 'sticky':
      drawStickyPDF(page, item, scale, interFont, notoFont);
      break;
    case 'shape':
      drawShapePDF(page, item, scale);
      break;
    case 'text':
      drawTextPDF(page, item, scale, interFont, notoFont);
      break;
    case 'frame':
      drawFramePDF(page, item, scale, interFont, notoFont);
      break;
    case 'image':
      await drawImagePDF(page, item, scale);
      break;
    case 'document':
      await drawDocumentPDF(page, item, scale, interFont, notoFont);
      break;
    case 'freehand':
      drawFreehandPDF(page, item, scale);
      break;
    case 'mindmap':
      drawMindMapPDF(page, item, scale, interFont, notoFont);
      break;
  }
  
  page.restore();
}

function drawStickyPDF(
  page: PDFPage, 
  item: ExportItem, 
  scale: number,
  interFont: PDFFont,
  notoFont: PDFFont
): void {
  // Background
  page.drawRectangle({
    x: 0, y: 0,
    width: item.width, height: item.height,
    color: rgb(...hexToRgb(item.style.backgroundColor || '#fff8d6')),
    borderColor: rgb(0, 0, 0, 0.1),
    borderWidth: 1 * scale,
  });
  
  // Text - draw glyph by glyph for precise positioning
  if (item.shapedText) {
    const dir = detectDirection(item.content.text);
    const font = dir === 'rtl' ? notoFont : interFont;
    
    for (const run of item.shapedText) {
      const glyphIds = run.glyphs.map(g => g.id);
      const positions = run.glyphs.map(g => ({ x: g.xAdvance, y: 0 }));
      
      // Start position
      let x = 8 * scale;
      if (run.dir === 'rtl') {
        const totalWidth = run.glyphs.reduce((sum, g) => sum + g.xAdvance, 0);
        x = item.width - 8 * scale - totalWidth;
      }
      
      page.drawGlyphs({
        font,
        glyphs: glyphIds,
        positions: run.glyphs.map(g => ({ x: x + g.xOffset, y: 8 * scale + g.yOffset })),
        fontSize: 16 * scale,
        color: rgb(...hexToRgb('#1a1a2e')),
      });
    }
  }
}

function drawConnectorPDF(
  page: PDFPage,
  conn: ExportConnector,
  scale: number,
  interFont: PDFFont,
  notoFont: PDFFont
): void {
  const strokeWidth = (conn.style.strokeWidth || 2) * scale;
  const strokeColor = rgb(...hexToRgb(conn.style.strokeColor || '#6a6a8a'));
  
  // Path
  const path = buildConnectorPath(conn);
  page.drawSVGPath(path, {
    color: strokeColor,
    width: strokeWidth,
    lineCap: 'round',
    lineJoin: 'round',
    dashArray: getDashArray(conn.style.strokeStyle, scale),
  });
  
  // Arrowheads
  if (conn.style.targetArrowhead !== 'none') {
    drawArrowheadPDF(page, conn.target, conn.style.targetArrowhead, strokeColor, scale, false);
  }
  if (conn.style.sourceArrowhead !== 'none') {
    drawArrowheadPDF(page, conn.source, conn.style.sourceArrowhead, strokeColor, scale, true);
  }
  
  // Label
  if (conn.label && conn.label.shapedText) {
    const dir = detectDirection(conn.label.text);
    const font = dir === 'rtl' ? notoFont : interFont;
    
    for (const run of conn.label.shapedText) {
      const glyphIds = run.glyphs.map(g => g.id);
      page.drawGlyphs({
        font,
        glyphs: glyphIds,
        positions: run.glyphs.map(g => ({ x: g.xAdvance, y: 0 })),
        fontSize: 12 * scale,
        x: conn.label.position.x,
        y: layout.height - conn.label.position.y,
        color: rgb(...hexToRgb('#1a1a2e')),
      });
    }
  }
}
```

---

## Test Matrix

### Visual Regression Tests (All Must Match Reference)

| Test | Format | Objects | Arabic | Reference |
|---|---|---|---|---|
| 1 | PNG | Single sticky (Arabic) | Yes | ✓ |
| 2 | PNG | Single sticky (Mixed) | Yes | ✓ |
| 3 | PNG | 5 items (various) | Mixed | ✓ |
| 4 | PNG | Connector + items | No | ✓ |
| 5 | PNG | Frame with content | Mixed | ✓ |
| 6 | PNG | Freehand strokes | No | ✓ |
| 7 | PNG | Mind map | Arabic | ✓ |
| 8 | PNG | Document (Tiptap) | Mixed | ✓ |
| 9 | PNG | PDF page + annotation | No | ✓ |
| 10 | PNG | 100 items | Mixed | ✓ |
| 11 | SVG | Single sticky (Arabic) | Yes | ✓ |
| 12 | SVG | Single sticky (Mixed) | Yes | ✓ |
| 13 | SVG | Connector + items | No | ✓ |
| 14 | SVG | Frame with content | Mixed | ✓ |
| 15 | SVG | Document | Mixed | ✓ |
| 16 | SVG | Text selectable | All | ✓ |
| 17 | PDF | Single sticky (Arabic) | Yes | ✓ |
| 18 | PDF | Connector + items | No | ✓ |
| 19 | PDF | Frame with content | Mixed | ✓ |
| 20 | PDF | Document | Mixed | ✓ |
| 21 | PDF | Text selectable | All | ✓ |
| 22 | PDF | Font embedded | All | ✓ |
| 23 | PNG @300 DPI | All types | Mixed | ✓ |
| 24 | PNG transparent BG | Selection | No | ✓ |

### Functional Tests

| Test | Description | Pass Criteria |
|---|---|---|
| Export selection | Select 3 items → Export PNG | Only selected items in output |
| Export frame | Right-click frame → Export SVG | Only frame content |
| Export board | Entire board → PDF | All content, multi-page if frames |
| DPI options | 72/150/300 DPI PNG | Correct pixel dimensions |
| Background options | Transparent/Canvas/White | Correct background |
| Font embedding | SVG/PDF with Arabic | Fonts load, text selectable |
| Large board | 5k objects → PNG | Completes <30s, <2GB RAM |
| Arabic shaping | All exports | Matches canvas visual |
| Connector labels | All exports | Positioned correctly |
| Rotation | Rotated items | Correct in export |

---

## Performance Targets

| Export | 100 items | 1,000 items | 5,000 items |
|---|---|---|---|
| PNG @150 DPI | <500ms | <2s | <10s |
| SVG | <300ms | <1s | <5s |
| PDF | <1s | <3s | <15s |

Memory: <500MB peak during 5k export

---

## Validation Steps

### Step 1: Unit Tests
```bash
npm test -- --testPathPattern=export
```
- Layout computation correct
- Coordinate transforms correct
- Path building correct

### Step 2: Visual Regression
```bash
npm run test:visual -- --testPathPattern=export
```
- Pixel-perfect comparison vs reference images
- Threshold: 0.1% pixel difference

### Step 3: Functional Tests
```bash
npm run test:e2e -- --testPathPattern=export
```
- All export dialog flows
- File output valid (open in viewers)

### Step 4: Arabic Validation
```bash
npm run test:arabic -- --testPathPattern=export
```
- All 27 Arabic test cases pass in exports

### Step 5: Performance Benchmarks
```bash
npm run bench:export
```
- Measure export times at each scale
- Profile memory usage

---

## Risk Mitigation

| Risk | Mitigation |
|---|---|
| PDF generation too slow | Stream PDF, chunk large boards |
| SVG font embedding large | Subset fonts per export |
| Canvas 2D context limits | Chunk large canvases, tile |
| Arabic glyph positioning off | Test against reference renderer |
| Memory spike on large export | Workers, streaming, cleanup |

---

## Timeline

| Week | Deliverable |
|---|---|
| 1 | Layout engine, PNG exporter (Canvas 2D) |
| 2 | SVG exporter, font embedding |
| 3 | PDF exporter (pdf-lib + harfbuzzjs) |
| 4 | Visual regression, performance, all object types |

---

## Output

Report: `m0-export-rendering-report.md` with:
- Visual regression results (screenshots)
- Performance benchmarks table
- Functional test results
- Arabic validation matrix
- File size comparisons
- Known issues/limitations
- Go/No-go for production export pipeline