# Open Questions — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Decision Framework

Each question uses:
- **Impact**: High/Medium/Low (product, architecture, UX, schedule)
- **Urgency**: Before M0 / Before R1 / Before R2+ / Can defer
- **Decision Owner**: Engineering Lead / Product Owner / User
- **Options**: Concrete alternatives with trade-offs
- **Recommendation**: Preliminary engineering view

---

## Q1: Font Bundling & Licensing

**Impact**: High (Arabic rendering, export fidelity, legal)
**Urgency**: Before M0
**Owner**: Product Owner + Engineering Lead

### Context
Arabic text requires font with full glyph coverage (shaping, ligatures, diacritics). Export (SVG/PDF) must embed or reference same font for fidelity. Windows system fonts vary by version.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Bundle Noto Sans Arabic + Inter** (OFL) | Free, complete coverage, consistent across machines, embeddable | ~2MB added to installer |
| **Bundle Amiri + Inter** (OFL) | Traditional Arabic style, OFL | Different aesthetic, may not match UI |
| **Use system fonts only** | Zero bundle size | Inconsistent rendering, export broken on machines without fonts, Arabic glyph gaps on older Windows |
| **Download on first run** | Smaller installer | Requires network (violates offline), user friction |

### Recommendation
**Bundle Noto Sans Arabic (Variable) + Inter (Variable)** under OFL. Total ~1.5MB compressed. Embed in SVG/PDF exports. Subset for Arabic-only documents if size critical.

### Decision Needed
Product Owner confirms aesthetic direction (modern geometric vs traditional). Engineering confirms variable font support in Canvas/SVG/PDF pipeline.

---

## Q2: Application Update Mechanism

**Impact**: High (security, user experience, offline constraint)
**Urgency**: Before R1
**Owner**: Product Owner

### Context
App is offline-first. No auto-update via network. User must manually get updates.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Manual only**: User downloads .exe/.msi from website/GitHub Releases | Fully offline, simple, user control | User may miss security fixes, fragmentation |
| **Check-only**: App checks GitHub Releases API on startup (opt-in), notifies if update available | User aware, still manual install | Requires network call (opt-in), privacy consideration |
| **Winget/Chocolatey/Scoop** | Standard Windows package managers, update via CLI | Requires user knowledge, not all users use them |
| **Built-in updater (Squirrel/Electron-updater)** | Familiar UX, delta updates | Complexity, code signing required, network call |

### Recommendation
**Option 2 (Check-only, opt-in)** + **Option 3 (Publish to Winget)**.
- Default: no network calls ever (privacy)
- Settings: "Check for updates on startup" (off by default)
- If enabled: single HEAD request to GitHub Releases, compare version
- Notification toast with link to release page
- Document Winget install: `winget install OnePillar.OnePillar`

### Decision Needed
Product Owner confirms: Is any network call at startup acceptable (opt-in)? Code signing certificate budget for Electron-updater?

---

## Q3: Clipboard Format for Cross-Board Paste

**Impact**: Medium (UX, data fidelity)
**Urgency**: Before R1
**Owner**: Engineering Lead

### Context
Copy/paste between boards needs full fidelity (style, content, connectors). OS clipboard supports limited standard formats.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Custom MIME type** (`application/x-onepillar-objects`) + JSON payload | Full fidelity, versionable, extensible | Only works within OnePillar instances |
| **Standard formats only** (text/plain, text/html, image/png) | Works with other apps | Lossy: no connectors, limited styling, no records |
| **Hybrid**: Custom type + HTML fallback | Best of both | More complex serialization |
| **File-based**: Write .lboard fragment to temp file, use `FileList` | Handles large data, works across processes | Slower, temp file cleanup |

### Recommendation
**Hybrid**: Primary = custom MIME (`application/vnd.onepillar.objects+json`) with full object graph. Fallback = HTML (for text/shapes) + PNG (for images). On paste: try custom → fallback → OS formats.

### Decision Needed
Engineering confirms custom MIME registration on Windows (registry) for drag-drop from Explorer? Or keep in-memory only?

---

## Q4: Asset Deduplication Strategy

**Impact**: Medium (storage, import/export speed, backup size)
**Urgency**: Before R1
**Owner**: Engineering Lead

### Context
Same image used multiple times (e.g., logo on every frame). Content-addressed storage (hash-based) enables deduplication.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Full deduplication**: Single file per hash, ref-count | Minimal disk usage, fast export (refs only) | Complex ref-counting, GC needed, rename = new hash |
| **Per-board copy**: Each board gets own asset copy | Simple, isolation, no GC | Disk bloat, slow export (duplicate copy) |
| **Hybrid**: Dedupe within board, copy across boards | Balance | Still cross-board duplication |

### Recommendation
**Full deduplication** (as per Domain Model). Asset table with `hash` PK, `ref_count`. Ingest computes SHA-256, checks existing. GC runs on backup/schedule. Export `.lboard` stores asset hashes + inline data for missing hashes.

### Decision Needed
None — aligns with PRD WS-5 "including assets" and Domain Model. Confirm GC schedule (monthly? on backup?).

---

## Q5: Schema Migration Policy

**Impact**: High (data integrity, user trust)
**Urgency**: Before R1
**Owner**: Engineering Lead

### Context
SQLite schema evolves. Users may skip versions. Must not lose data.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Sequential migrations only**: v1→v2→v3, must run in order | Simple, tested path | User on v1 jumping to v4 must run all |
| **Idempotent migrations**: Each migration checks current state | Skip-safe, re-runnable | More complex migration code |
| **Full export/import on major version**: Export .lboard, fresh install, import | Guaranteed clean state | User friction, slow for large boards |
| **Auto-backup + migrate**: Backup .db before each migration, auto-run all pending | Safe, hands-off | Backup storage, time on startup |

### Recommendation
**Auto-backup + sequential idempotent migrations**.
- `PRAGMA user_version` tracks schema version
- On startup: if `user_version` < target → run migrations in order
- Each migration: `IF NOT EXISTS` checks, wrapped in transaction
- Pre-migration: auto-backup `.db` to `backups/pre-migration-{timestamp}.db`
- Max 5 backups retained
- Major version (R1→R2) may require full export/import if breaking

### Decision Needed
Engineering confirms migration test strategy (automated v1→vN tests).

---

## Q6: Search Ranking & Arabic Stemming

**Impact**: Medium (discoverability)
**Urgency**: Before R4 (WS-7)
**Owner**: Engineering Lead

### Context
SQLite FTS5 supports custom tokenizers. Arabic requires stemming/normalization for relevant results.

### Options

| Option | Pros | Cons |
|---|---|---|
| **FTS5 + Porter stemmer (English) + Arabic light stemmer** | Built-in, fast | Arabic light stemmer limited (no root extraction) |
| **Custom tokenizer (ICU + Snowball)** | Proper Arabic stemming | Compile ICU, larger binary, complexity |
| **Trigram/ngram tokenization** | Language-agnostic, fuzzy | Larger index, less precise |
| **External search (Meilisearch/Typesense)** | Best relevance, Arabic support | Extra process, memory, complexity |

### Recommendation
**FTS5 with custom tokenizer using `sqlite3_tokenizer` API**.
- English: Porter2 (built-in)
- Arabic: Custom lightweight stemmer (ISRI or light10) compiled as loadable extension
- Fallback: trigram for partial matches
- Defer to R4; M0-R3 use simple prefix match

### Decision Needed
Engineering evaluates compile-time dependency for Arabic stemmer extension vs pure JS tokenizer in app (slower index).

---

## Q7: Pen Pressure & Windows Ink Integration

**Impact**: High (ink quality, pen tablet support)
**Urgency**: Before M0 (validates OB-2)
**Owner**: Engineering Lead

### Context
`perfect-freehand` expects pressure data. Windows provides via Pointer Events (PointerEvent.pressure) or Win32 Ink API.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Pointer Events (standard)** | Web standard, works in Electron renderer, pressure 0–1 | May not expose all tablet features (tilt, azimuth) |
| **Win32 RealTimeStylus / Ink API via Node addon** | Full tablet data (tilt, rotation, azimuth) | Native module, compile per Node/Electron version, complexity |
| **Hybrid**: Pointer Events primary, native addon optional for advanced | Best compatibility | Two code paths |

### Recommendation
**Pointer Events only for M0/R1**. `perfect-freehand` works with pressure 0–1. Tilt/azimuth are nice-to-have (P2). Native addon only if user demand for professional pen features.

### Decision Needed
Engineering validates `perfect-freehand` pressure mapping with Wacom/iPad-sidecar/Surface Pen on Windows 10/11 in Electron.

---

## Q8: Large Board Virtualization Strategy

**Impact**: High (NF-2, NF-3, NF-4)
**Urgency**: Before M0 (validates canvas tech)
**Owner**: Engineering Lead

### Context
5,000 objects at 60fps requires viewport culling + LOD. React Flow has virtualization but may need customization.

### Options

| Option | Pros | Cons |
|---|---|---|
| **React Flow built-in virtualization** | Integrated, maintained | May not cull connectors, limited LOD |
| **Custom R-tree + canvas renderer** | Full control, best perf | Reimplement React Flow features, high effort |
| **React Flow + custom node wrapper (lazy mount)** | Keep React Flow, add culling | Connector culling still hard |
| **OffscreenCanvas + Web Worker** | Main thread free, 60fps guaranteed | Complex sync, React Flow not designed for it |

### Recommendation
**React Flow built-in + custom viewport culling for connectors**.
- M0 prototype: stress test React Flow virtualization at 5k nodes
- If insufficient: implement R-tree spatial index for items + connectors, render only visible
- LOD: simplify shapes at zoom < 25%, hide labels at zoom < 15%
- Use `react-window` pattern for UI lists (layers, frames)

### Decision Needed
M0 prototype results determine path. Engineering allocates 2 weeks for M0 canvas validation.

---

## Q9: PDF Annotation Persistence Model

**Impact**: Medium (data model, export fidelity)
**Urgency**: Before R4 (DS-2)
**Owner**: Product Owner + Engineering Lead

### Context
Annotations on PDF pages: stored as overlay (separate objects) or embedded in PDF?

### Options

| Option | Pros | Cons |
|---|---|---|
| **Overlay only**: Annotations as OnePillar items (freehand, shapes, text) positioned over PDF page | Native editing, versioned, searchable, export to .lboard | Export annotated PDF requires rasterization + overlay composition |
| **Embed in PDF**: Modify PDF with annotations (pdf-lib) | Standard PDF annotations, viewable in other readers | Complex, loses OnePillar editability, versioning hard |
| **Both**: Overlay for editing, flatten to PDF on export | Best of both | Double implementation |

### Recommendation
**Overlay only for R4**. Annotations = OnePillar items (freehand, shape, text) with `parentId` = PDF page item. Export annotated PDF (P1) = render PDF page + overlay to raster/vector. Keeps data model clean.

### Decision Needed
Product Owner confirms: Is "viewable in Adobe Reader" a P0 for annotated PDF export? If yes, need embed path.

---

## Q10: Command Palette Scope

**Impact**: Medium (UX, keyboard accessibility)
**Urgency**: Before R4 (CV-8)
**Owner**: Product Owner

### Context
Command palette (Ctrl+K) — how many commands? All menu items? Contextual?

### Options

| Option | Pros | Cons |
|---|---|---|
| **Global only**: All 100+ commands always searchable | Complete, predictable | Noise, hard to find context-specific |
| **Contextual**: Commands filtered by focus (canvas, panel, dialog) | Relevant, faster | Complex state, may hide expected commands |
| **Hybrid**: Global + contextual sections | Best UX | More design/implementation |

### Recommendation
**Hybrid**: Top results = contextual (canvas-focused), below = global. Sections labeled "Canvas", "Board", "View", "Edit", "Export", "Settings". Keyboard: `Ctrl+K` opens, `Tab` switches sections.

### Decision Needed
Product Owner reviews command taxonomy. Engineering estimates registry implementation.

---

## Q11: Minimum Windows Version

**Impact**: Medium (compatibility, API availability)
**Urgency**: Before M0 (dev environment)
**Owner**: Product Owner

### Context
Windows 10/11 stated. Specific build affects: Pointer Events, WebView2, ICU, packaging.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Windows 10 1903+ (build 18362)** | Broad coverage, Pointer Events stable | Older than 2026 |
| **Windows 10 21H2+ (build 19044)** | LTSC, longer support | Excludes older 10 |
| **Windows 11 22H2+** | Modern APIs, better touch/pen | Excludes Windows 10 users |

### Recommendation
**Windows 10 1903+ (18362)**. Electron 30+ supports this. Covers 99%+ of active Windows 10/11. Document minimum.

### Decision Needed
Product Owner confirms. Engineering validates Electron version support matrix.

---

## Q12: Telemetry / Crash Reporting (Opt-in)

**Impact**: Low (privacy, debugging)
**Urgency**: Can defer (post-R1)
**Owner**: Product Owner

### Context
PRD: "No telemetry". But crash reports help fix bugs.

### Options

| Option | Pros | Cons |
|---|---|---|
| **Zero telemetry** | Pure privacy, simple | No field crash data |
| **Opt-in crash reports only** (Sentry/Electron-crash-reporter, no PII) | Debug production crashes | User must opt-in, still network call |
| **Local crash logs only** | Private, reviewable by user | User must manually share |

### Recommendation
**Local crash logs only** (written to `%APPDATA%/OnePillar/logs/`). User can zip and share. No network. Document in privacy policy.

### Decision Needed
Product Owner confirms strict "no network ever" includes crash reporting.

---

## Q13: Board Thumbnail Generation

**Impact**: Medium (dashboard UX, WS-1)
**Urgency**: Before R1
**Owner**: Engineering Lead

### Context
Dashboard shows board thumbnails. Generated from canvas.

### Options

| Option | Pros | Cons |
|---|---|---|
| **On-save**: Render canvas to offscreen canvas → downscale → save as asset | Current, accurate | Save latency, main thread |
| **Background**: Worker generates after autosave | Non-blocking | Complex, stale thumbs possible |
| **On-demand**: Generate when dashboard opens | Always fresh | Dashboard load lag |
| **Hybrid**: Cache thumb asset, invalidate on board change, regen in background | Best UX | Most complex |

### Recommendation
**On-save for M0/R1** (simple, acceptable latency for <5k objects). Optimize to background worker in R2+.

### Decision Needed
None — engineering decision. M0 validates render-to-image performance.

---

## Q14: Custom Shape Library Format

**Impact**: Low (extensibility)
**Urgency**: Can defer (P2)
**Owner**: Product Owner

### Context
Users may want custom diagram shapes (DG-3 P2).

### Options

| Option | Pros | Cons |
|---|---|---|
| **JSON schema** (shape def + SVG path) | Portable, versionable | Design tool needed |
| **Import from Figma/SVG** | Designer-friendly | Figma API, SVG parsing |
| **Draw in-app** (pen → simplify → save as shape) | No external tools | Limited precision |

### Recommendation
Defer to P2. Start with JSON schema + SVG path. Provide example file.

### Decision Needed
None — defer.

---

## Q15: Screen/Voice Recording (R5) — Local Only

**Impact**: High (R5 scope, privacy)
**Urgency**: Before R5
**Owner**: Product Owner

### Context
"Talktrack equivalent" recorded locally. No cloud.

### Options

| Option | Pros | Cons |
|---|---|---|
| **MediaRecorder API** (screen + mic) | Web standard, no native | Browser limits (tab only?), permission prompts |
| **Native FFmpeg/Electron desktopCapturer** | Full screen, system audio, high quality | Native module, larger binary |
| **Windows Game Bar / Game DVR API** | OS-level, performant | Windows 10+, user may disable |

### Recommendation
**Electron `desktopCapturer` + MediaRecorder**. Get screen source → record to WebM → convert to MP4 via FFmpeg.wasm (no native). Audio: microphone only (system audio complex).

### Decision Needed
Product Owner confirms: microphone only OK? Screen region selection? Max duration?

---

## Summary: Decisions Required Before M0

| # | Question | Owner | Deadline |
|---|---|---|---|
| Q1 | Font bundling | Product + Eng | M0 start |
| Q7 | Pen pressure validation | Eng | M0 start |
| Q8 | Canvas virtualization strategy | Eng | M0 start |
| Q11 | Min Windows version | Product | M0 start |

## Decisions Required Before R1

| # | Question | Owner | Deadline |
|---|---|---|---|
| Q2 | Update mechanism | Product | R1 start |
| Q3 | Clipboard format | Eng | R1 start |
| Q4 | Asset deduplication | Eng | R1 start |
| Q5 | Migration policy | Eng | R1 start |
| Q13 | Thumbnail generation | Eng | R1 start |

## Decisions Required Before R4

| # | Question | Owner | Deadline |
|---|---|---|---|
| Q6 | Search/Arabic stemming | Eng | R4 start |
| Q9 | PDF annotation model | Product + Eng | R4 start |
| Q10 | Command palette scope | Product | R4 start |

## Deferred (P2 / Post-R1)

| # | Question | Target |
|---|---|---|
| Q12 | Crash reporting | Post-R1 |
| Q14 | Custom shapes | P2 |
| Q15 | Screen recording | R5 |