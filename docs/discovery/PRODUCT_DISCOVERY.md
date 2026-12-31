# Product Discovery — OnePillar

Generated: 2026-12-31
Source: PRD OnePillar — Offline Visual Whiteboard.md (v1.0)

---

## 1. Product Vision

**OnePillar** is a Windows desktop application that delivers the Miro visual collaboration experience fully offline on a single computer. No internet connection, account, subscription, or board limits required. All data remains on the local disk.

**Working name**: OnePillar — final branding, icons, and templates will be unique to this product.

---

## 2. Problem Statement

Miro is a cloud-only product. The user requires the same visual workflow (infinite canvas, sticky notes, diagrams, planning, documents, presentations) without:
- Network dependency
- User accounts / authentication
- Subscription costs
- Board count limits
- Data leaving the local machine

---

## 3. Goals (from PRD)

| ID | Goal | Description |
|---|---|---|
| G1 | Offline-first | Every core workflow runs with networking disabled |
| G2 | Unified board | One board holds brainstorming, diagrams, planning, and study notes together |
| G3 | Crash safety | No work lost beyond the last 2 seconds of edits after crash/power loss |
| G4 | Portability | Boards export/import as a single file; exportable to open formats (PNG, SVG, PDF) |

---

## 4. Non-Goals (Explicit)

- Real-time collaboration, accounts, permissions, SSO, guest sharing, video calls
- Cloud integrations (Jira, Asana, Slack, Drive) and public marketplace
- Mobile and web versions
- AI features in v1.x (planned for R6 as optional local model via Ollama)

---

## 5. User Profile

**Single user** on Windows 10/11 PC with mouse/keyboard, optional pen tablet.
- Content in **Arabic and English** (both first-class languages)
- Works offline exclusively
- Expects desktop-grade performance and reliability

---

## 6. Use Cases (from PRD)

| ID | Use Case | Success Criteria |
|---|---|---|
| UC1 | Brainstorming | Capture 50 ideas by keyboard, cluster them, vote, rank |
| UC2 | Technical diagrams | Flowchart, UML, ERD, architecture diagrams with connectors that stay attached |
| UC3 | Project planning | Kanban board and timeline that share the same cards |
| UC4 | Study and notes | Mind maps, documents, annotated PDFs, searchable across boards |

---

## 7. Functional Requirements Summary (P0/P1)

### Workspace & Files (WS)
- **WS-1** P0: Dashboard — create, rename, duplicate, delete, folders, tags, favorites, thumbnails
- **WS-2** P0: Autosave within 2 seconds of any change
- **WS-3** P0: Trash with 30-day restore
- **WS-4** P0: Version history (auto snapshots + named versions) with restore
- **WS-5** P0: Export/import board as single `.lboard` file including assets
- **WS-6** P0: Export selection/frame/board to PNG, SVG, PDF
- **WS-7** P1: Full-text search across all boards (Arabic + English)
- **WS-8** P1: Scheduled backup to user-chosen folder

### Canvas & Editing (CV)
- **CV-1** P0: Zoom 5–400%, pan, zoom to fit/selection, minimap
- **CV-2** P0: Multi-select, move, resize, rotate, align, distribute, snap, grid
- **CV-3** P0: Undo/redo ≥ 200 steps per session
- **CV-4** P0: Copy/paste inside and between boards; paste images/text from Windows
- **CV-5** P0: Group, lock, bring forward, send back
- **CV-6** P0: Correct RTL rendering/editing for Arabic + mixed text
- **CV-7** P1: Light/dark themes
- **CV-8** P1: Command palette + configurable shortcuts

### Objects & Brainstorming (OB)
- **OB-1** P0: Sticky notes (colors, auto-fit text; Tab creates next)
- **OB-2** P0: Shapes, text blocks, pen (pressure), highlighter, eraser
- **OB-3** P0: Frames with titles, order list, navigation
- **OB-4** P1: Bulk paste (each line → sticky note)
- **OB-5** P1: Cluster by color/tag; dot voting with ranked results; timer

### Diagrams & Mind Maps (DG)
- **DG-1** P0: Straight/elbow/curved connectors bound to anchors; follow moved objects
- **DG-2** P0: Arrowhead styles, connector labels, line styles
- **DG-3** P0: Flowchart, UML, ERD, BPMN libraries with search
- **DG-4** P0: Mind map (keyboard child/sibling, collapse, auto-layout)
- **DG-5** P1: Auto-layout of selection (tree, layered)
- **DG-6** P1: Mermaid text → editable objects (flowcharts); other types render as images

### Planning (PL)
- **PL-1** P0: Cards (title, description, status, due date, tags, checklist, priority)
- **PL-2** P0: Kanban (custom columns, drag-drop, WIP limits)
- **PL-3** P0: Table (typed columns, sort, filter, group)
- **PL-4** P1: Timeline (day/week/month scales, dependencies)
- **PL-5** P0: Kanban/table/timeline are views of **same records** — one edit updates all
- **PL-6** P1: CSV import/export

### Documents, Study, Presentation (DS)
- **DS-1** P0: Rich-text document (headings, lists, tables, code blocks, links)
- **DS-2** P0: Import PDF pages onto canvas; highlight and annotate
- **DS-3** P1: Links between objects, frames, boards
- **DS-4** P1: Comment pins with resolve state
- **DS-5** P0: Presentation mode stepping through frames
- **DS-6** P1: Built-in templates (retro, SWOT, Kanban, mind map, study sheet) + save-as-template

---

## 8. Acceptance Criteria (Critical Flows)

| Flow | Criteria |
|---|---|
| **Offline** | Fresh install with all network adapters disabled → create, edit, export, reopen board. Network monitor records **zero outbound requests**. |
| **Crash safety** | Kill process during continuous editing → restart → board opens with ≤ 2 seconds data loss. |
| **Portability** | Export board with every object type → import on clean install → identical content + assets. |
| **Connectors** | Move, resize, group connected shapes → no connector detaches. |
| **Arabic** | Mixed Arabic/English in sticky note, document, table → correct order in editor AND in PNG/PDF export. |

---

## 9. Non-Functional Requirements (Targets)

| Area | Target |
|---|---|
| Startup | < 3 seconds to dashboard on SSD |
| Canvas | 60 fps pan/zoom at 1,000 objects; ≥ 30 fps at 5,000 |
| Board open | < 2 seconds for 5,000 objects |
| Memory | < 1 GB for 5,000-object board |
| Privacy | No telemetry, no remote fonts/scripts/update calls |
| Security | Renderer sandboxed, context isolation on, imported files validated, no script execution from imports |
| Accessibility | Full keyboard operation of main actions, visible focus, WCAG AA contrast |

---

## 10. Technical Architecture Decisions (from PRD)

| Layer | Decision | Rationale |
|---|---|---|
| Shell | Electron | One language (TS), consistent rendering, mature Windows installer |
| UI | React, TypeScript, Vite | Fast development, large ecosystem |
| Canvas | React Flow (xyflow), MIT | Viewport, nodes, connectors built in; documents/tables/cards are normal React components |
| Ink | perfect-freehand, MIT | Natural pen strokes |
| Rich text | Tiptap core, MIT | Extensible editor with RTL support (to be verified in M0) |
| Layout/diagrams | elkjs, Mermaid | Auto-layout and text-to-diagram |
| Storage | SQLite + assets folder | Transactions = crash safety; FTS5 = search |
| PDF | PDF.js | Local PDF rendering |

**Rejected**: tldraw (license key required), Excalidraw (finished editor, not customizable enough for tables/documents/shared records).

**Process model**: Main process owns DB + file system. Renderer accesses via typed, allow-listed IPC bridge.

---

## 11. Data Model (from PRD)

| Entity | Key Fields |
|---|---|
| Board | id, title, folder, tags, createdAt, updatedAt |
| Item | id, boardId, type, x, y, width, height, rotation, z, parentId, style, content |
| Connector | id, boardId, sourceItem, sourceAnchor, targetItem, targetAnchor, style, label |
| Record | id, boardId, fields (backs cards, table rows, timeline bars) |
| Asset | id, hash, mimeType, path, size |
| Snapshot | id, boardId, createdAt, name, data |

Schema changes ship with migrations + automatic pre-migration backup.

---

## 12. UX Layout (from PRD)

- **Dashboard** → Board view
- **Board view**: Left tool rail, top bar (board name, undo, export, present), contextual toolbar above selection, minimap + zoom controls bottom-right
- **Default shortcuts**: V=select, H=pan, N=sticky, S=shape, T=text, P=pen, L=connector, F=frame, Ctrl+K=command palette, Ctrl+Z=undo, Space+drag=pan

---

## 13. Delivery Plan (Milestones)

| Milestone | Scope | Exit Criteria |
|---|---|---|
| **M0 Prototype** | Canvas 5,000 nodes, Arabic editing, SQLite autosave | Section 7 canvas targets met OR canvas technology changed |
| **R1 Core Board** | Workspace, canvas, basic objects, export | Offline, crash, portability tests pass |
| **R2 Diagrams** | Libraries, connectors, mind maps, Mermaid | Connector test passes |
| **R3 Planning** | Records, Kanban, table, timeline | One record edit updates all views |
| **R4 Study & Facilitation** | Documents, PDF, presentation, templates, voting, timer | UC1 and UC4 completed end-to-end |
| **R5 Prototyping** | Wireframes, clickable links, local recording | Prototype plays offline |
| **R6 AI (later)** | Optional local model via Ollama: generate, cluster, summarize | App works fully with AI disabled |

**Dependency**: M0 gates everything. R1 defines data model for all later releases — must be stable before R2.

---

## 14. Risks (from PRD)

| Risk | Impact | Response |
|---|---|---|
| DOM rendering slows on large boards | High | Test in M0; render only visible items; simplify at low zoom |
| Full parity very large for one builder | High | Ship by release; R1 alone is usable |
| Arabic breaks in SVG/PDF export | Medium | Test in M0; embed local fonts |
| Database corruption / disk failure | High | Transactions, snapshots, scheduled external backup |
| Library license changes | Low | Pin versions; review licenses before upgrades |

---

## 15. Discovery Findings Classification

### Confirmed Requirements (from PRD)
All requirements in sections 5–6 are confirmed as baseline.

### Missing / Underspecified Requirements
| Area | Gap |
|---|---|
| Keyboard navigation | Full keyboard map for all tools not specified |
| Accessibility details | Focus order, ARIA roles, screen-reader testing not detailed |
| Error handling | No specification for corruption, disk full, import failures |
| Migration strategy | How schema migrations work when user skips versions |
| Asset deduplication | Content-addressed storage implied but not specified |
| Font bundling | Which Arabic/Latin fonts ship; licensing |
| Update mechanism | How app updates without internet (manual only?) |
| Clipboard formats | Exact formats for copy/paste between boards and OS |
| Performance budgets | Per-interaction budgets (e.g., drag latency) |
| Data retention | Trash 30 days — auto-purge? Manual? |

### Ambiguities
| Requirement | Ambiguity |
|---|---|
| WS-7 Full-text search | FTS5 on SQLite — ranking, Arabic stemming, cross-board scope? |
| CV-6 Arabic RTL | "Correct RTL rendering" — BiDi algorithm, punctuation, numbers, mixed runs? |
| PL-5 Shared records | Sync strategy: reactive? event-sourced? last-write-wins? |
| DG-6 Mermaid import | Only flowcharts editable? Others render as static images? |
| DS-2 PDF annotation | Annotation persistence — in PDF or overlay? Export annotated PDF? |

### Conflicts
None identified in PRD.

### Technical Risks (Expanded)
| Risk | Detail |
|---|---|
| React Flow + Tiptap + perfect-freehand coexistence | Three canvas-like systems (React Flow nodes, Tiptap editors, freehand paths) on same viewport — z-order, event routing, performance |
| SQLite + Electron main/renderer IPC | High-frequency autosave (2s) through IPC — serialization overhead, backpressure |
| Arabic + React Flow + PDF.js | Text shaping in canvas (SVG/Canvas), PDF export, PDF.js rendering — all must agree |
| 5,000 objects @ 60fps | React reconciliation + DOM nodes — virtualization essential |
| Pen pressure + perfect-freehand | Windows Ink / Pointer Events — pressure data availability varies by device |

### Product Decisions Required
1. **Font licensing**: Which Arabic/Latin fonts to bundle? (Noto Sans Arabic? Amiri? Inter?)
2. **Update delivery**: Manual downloads only? Background check with user consent?
3. **Clipboard format**: Custom MIME type for cross-board paste? Standard formats only?
4. **Asset storage**: Content-addressed (hash-based) deduplication?
5. **Migration policy**: Auto-migrate on open? Prompt? Backup location?

---

## 16. Next Steps

1. Complete REQUIREMENTS_SPECIFICATION.md with formal traceable requirements
2. Create REQUIREMENTS_TRACEABILITY.md matrix
3. Build DOMAIN_MODEL.md with entity relationships and invariants
4. Document USER_JOURNEYS.md for all 4 use cases + edge cases
5. Capture OPEN_QUESTIONS.md for user decisions
6. Expand RISK_REGISTER.md with mitigation details
7. Begin technical research (canvas, Arabic, SQLite, Electron security)