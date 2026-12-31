# Milestone Breakdown — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Milestone Overview

| Milestone | Name | Duration | Start | End | Gate |
|---|---|---|---|---|---|
| **M0** | Technical Validation & Prototypes | 8 weeks | Week 1 | Week 8 | All prototypes pass |
| **R1** | Core Board | 12 weeks | Week 9 | Week 20 | Offline, crash, portability tests pass |
| **R2** | Diagrams | 8 weeks | Week 21 | Week 28 | Connector test passes |
| **R3** | Planning | 8 weeks | Week 29 | Week 36 | Shared records sync verified |
| **R4** | Study & Facilitation | 10 weeks | Week 37 | Week 46 | UC1 & UC4 end-to-end |
| **R5** | Prototyping | 6 weeks | Week 47 | Week 52 | Prototype plays offline |
| **R6** | Local AI (Optional) | TBD | Post-R5 | TBD | App works with AI disabled |

**Total to R5**: ~52 weeks (1 year)
**Team**: 1 engineer (full-stack)

---

## M0: Technical Validation (Weeks 1-8)

**Goal**: Validate highest-risk technical decisions before building product features.

### Deliverables

| Prototype | Success Criteria | Week |
|---|---|---|
| Canvas Performance | ≥30fps at 5k objects, <2s load, <1GB RAM | 4 |
| Arabic Editing | All 27 test cases pass, exports correct | 4 |
| SQLite Autosave | ≤2s latency, crash recovery works | 4 |
| Crash Recovery | All chaos tests pass, data loss ≤2s | 6 |
| Export Rendering | Visual regression 0 diff, all formats work | 6 |

### Exit Criteria (ALL must pass)

- [ ] Canvas: 60fps@1k, 30fps@5k, mount<2s, load<2s, mem<1GB
- [ ] Arabic: 27/27 test cases pass in editor + PNG/SVG/PDF
- [ ] Autosave: Avg latency <500ms, max <2s, crash recovery ≤2s loss
- [ ] Crash: All 5 chaos tests pass, DB integrity always "ok"
- [ ] Export: 24/24 visual regression tests pass, Arabic correct
- [ ] Decision: Go/No-go on React Flow, SQLite, Electron stack

### Risk Mitigation

If any prototype fails → pivot documented in ADR, alternative evaluated.

---

## R1: Core Board (Weeks 9-20)

**Goal**: Usable infinite canvas with basic objects, persistence, export.

### Epics & Features

| Epic | Features | Weeks |
|---|---|---|
| **E1: Project Setup** | Electron + React + Vite + TypeScript, CI/CD, linting, testing | 9-10 |
| **E2: Dashboard** | Board list, folders, tags, favorites, thumbnails, create/rename/duplicate/delete, Trash (30d) | 10-12 |
| **E3: Canvas Engine** | React Flow integration, viewport (zoom/pan/minimap), grid, snap | 11-13 |
| **E4: Basic Objects** | Sticky notes (colors, auto-fit, Tab→new), Shapes (7 types), Text blocks, Frames | 12-14 |
| **E5: Connectors** | Straight/elbow/curved, 9 anchors, arrowheads, labels, line styles | 13-15 |
| **E6: Selection & Transform** | Multi-select, marquee, move/resize/rotate, align/distribute, group/ungroup, lock, z-order | 14-16 |
| **E7: Undo/Redo** | Command pattern, 200 steps, grouped micro-ops | 15-16 |
| **E8: Persistence** | SQLite schema, autosave (2s), snapshots, version history, Trash | 16-17 |
| **E9: Import/Export** | .lboard round-trip, PNG/SVG/PDF export (selection/frame/board) | 17-18 |
| **E10: Themes & Accessibility** | Light/dark/system, keyboard shortcuts, WCAG AA, focus management | 18-19 |
| **E11: Polish & R1 Gate** | Bug fixes, performance tuning, offline test, crash test, portability test | 19-20 |

### R1 Exit Criteria

- [ ] Offline test: Network disabled → create, edit, export, reopen board, 0 outbound requests
- [ ] Crash test: Kill during edit → restart → ≤2s data loss
- [ ] Portability test: Export all object types → import clean install → identical
- [ ] Connector test: Move/resize/group → no detachment
- [ ] Arabic test: Mixed RTL/LTR in sticky, document, table → correct in editor + exports
- [ ] Performance: 60fps@1k, 30fps@5k, load<2s, mem<1GB
- [ ] Installer: NSIS installer works on clean Win10/11 VM

---

## R2: Diagrams (Weeks 21-28)

**Goal**: Professional diagram capabilities with libraries, mind maps, Mermaid.

### Epics & Features

| Epic | Features | Weeks |
|---|---|---|
| **E1: Diagram Libraries** | Flowchart, UML, ERD, BPMN shape palettes with search, drag-to-canvas | 21-22 |
| **E2: Advanced Connectors** | Waypoint editing, obstacle avoidance (P2), connector label enhancements | 22-23 |
| **E3: Mind Maps** | Keyboard-driven (Tab/Enter), collapse/expand, auto-layout (elkjs), drag reparent | 23-24 |
| **E4: Auto-Layout** | Tree, layered (elkjs), respect connectors, undoable | 24-25 |
| **E5: Mermaid Import** | Flowchart → native editable, other types → SVG image, error reporting | 25-26 |
| **E6: Diagram Polish** | Style panels, connector routing improvements, library management | 26-27 |
| **E7: R2 Gate** | Connector stress test, Mermaid round-trip, mind map keyboard flow | 28 |

### R2 Exit Criteria

- [ ] All 4 libraries: shapes drag, connect, style
- [ ] Mind map: Tab child, Enter sibling, collapse, auto-layout
- [ ] Auto-layout: Tree + Layered on selection, respects connectors
- [ ] Mermaid: Flowchart → native editable, others → image
- [ ] Connector test: 1000 connectors, move items → all attached

---

## R3: Planning (Weeks 29-36)

**Goal**: Kanban, Table, Timeline sharing single record source.

### Epics & Features

| Epic | Features | Weeks |
|---|---|---|
| **E1: Record Model** | Card fields (title, desc, status, due, tags, checklist, priority, estimate, deps), validation | 29-30 |
| **E2: Kanban View** | Custom columns, drag-drop, WIP limits, swimlanes (P2), quick-add, filters | 30-31 |
| **E3: Table View** | TanStack Table, typed columns, sort/filter/group, inline edit, CSV export | 31-32 |
| **E4: Timeline View** | Day/week/month scales, drag dates, dependencies, milestones, critical path | 32-33 |
| **E5: Shared Records Sync** | Single PlanningStore, reactive views, cross-view instant sync, conflict resolution | 33-34 |
| **E6: CSV Import/Export** | Round-trip, column mapping, preview, error report | 34-35 |
| **E7: R3 Gate** | Edit in any view → all update <16ms, 1000 concurrent edits 0 divergence | 36 |

### R3 Exit Criteria

- [ ] Kanban: Custom columns, drag-drop status, WIP visual
- [ ] Table: Sort, filter, group, inline edit, CSV
- [ ] Timeline: Scales, drag dates, dependencies, milestones
- [ ] **Critical**: Edit in Kanban → Table + Timeline update instantly (and vice versa)
- [ ] CSV: Import → cards created, Export → round-trip identical

---

## R4: Study & Facilitation (Weeks 37-46)

**Goal**: Documents, PDF annotation, presentation, templates, voting, timer.

### Epics & Features

| Epic | Features | Weeks |
|---|---|---|
| **E1: Rich Text Documents** | Tiptap integration, blocks (H1-3, lists, code, tables, images), slash commands, RTL | 37-38 |
| **E2: PDF Import & Annotation** | PDF.js page rendering, lazy load, highlight/pen/text note/shape annotations, overlay model | 38-40 |
| **E3: Links & Comments** | Object/frame/board/URL links, link manager, comment pins with threads/resolve | 40-41 |
| **E4: Presentation Mode** | Frame-based slides, keyboard nav, laser pointer, full-screen, presenter notes (P2) | 41-42 |
| **E5: Templates** | Built-in (Retro, SWOT, Kanban, Mind Map, Study Sheet), save as template, gallery | 42-43 |
| **E6: Facilitation** | Dot voting (ranked), timer (countdown, sound), clustering by color/tag | 43-44 |
| **E7: Search** | FTS5 full-text, Arabic tokenizer, cross-board, results with snippets | 44-45 |
| **E8: R4 Gate** | UC1 (Brainstorming) + UC4 (Study) complete end-to-end | 46 |

### R4 Exit Criteria

- [ ] Documents: All block types, formatting, tables, code blocks, RTL
- [ ] PDF: Import → pages as objects, annotate (highlight, pen, notes), export annotated
- [ ] Links: Create between objects/frames/boards/URLs, navigate, broken detection
- [ ] Comments: Pins, threads, resolve, filter, export with board
- [ ] Presentation: Frames as slides, nav keys, laser, offline
- [ ] Templates: 5 built-in, save custom, use from gallery
- [ ] Voting: Dot votes, ranked results, timer with sound
- [ ] Search: Cross-board, Arabic+English, snippets, navigate to result

---

## R5: Prototyping (Weeks 47-52)

**Goal**: Wireframe kit, clickable prototypes, local screen/voice recording.

### Epics & Features

| Epic | Features | Weeks |
|---|---|---|
| **E1: Wireframe Kit** | Low-fidelity shapes (browser, mobile, form elements), wireframe style toggle | 47-48 |
| **E2: Clickable Prototypes** | Frame links, hotspot areas, transition animations, prototype mode | 48-49 |
| **E3: Local Recording** | Screen capture (desktopCapturer), microphone, WebM→MP4 (FFmpeg.wasm), playback | 49-50 |
| **E4: Prototype Player** | Full-screen player, navigation, comments overlay | 50-51 |
| **E5: R5 Gate** | Create wireframe → link frames → record walkthrough → play offline | 52 |

### R5 Exit Criteria

- [ ] Wireframe shapes: Browser, mobile, inputs, buttons, navigation
- [ ] Prototypes: Clickable hotspots, transitions, frame-to-frame links
- [ ] Recording: Screen + mic, saves MP4 locally, plays in app
- [ ] Player: Plays prototype with recording overlay

---

## R6: Local AI (Post-R5, Optional)

**Goal**: Optional local AI via Ollama for generation, clustering, summarization.

### Epics & Features

| Epic | Features |
|---|---|
| **E1: Ollama Integration** | Model discovery, pull, chat completion API |
| **E2: Generate** | Sticky notes from prompt, mind map from topic, diagram from description |
| **E3: Cluster** | Semantic clustering of sticky notes, auto-group |
| **E4: Summarize** | Document summary, board summary, meeting notes |
| **E5: Gate** | All features work with AI completely disabled |

### R6 Constraint

**App must remain fully functional with AI disabled.** No hard dependency on Ollama.

---

## Milestone Dependencies

```
M0 ──► R1 ──► R2 ──► R3 ──► R4 ──► R5 ──► R6
       │      │      │      │      │
       │      │      │      │      └── Optional, independent
       │      │      │      └── Needs R1 canvas, R3 records
       │      │      └── Needs R1 canvas, connectors
       │      └── Needs R1 core (canvas, objects, persistence)
       └── Validates all tech choices
```

---

## Resource Allocation (Single Engineer)

| Phase | Focus | % Time |
|---|---|---|
| M0 | Prototypes, research, architecture | 100% |
| R1 | Core features, infrastructure | 100% |
| R2 | Diagram features | 100% |
| R3 | Planning features | 100% |
| R4 | Document/PDF/Presentation | 100% |
| R5 | Prototype features | 100% |
| R6 | AI integration (if pursued) | 100% |

---

## Risk-Adjusted Timeline

| Milestone | Optimistic | Realistic | Pessimistic |
|---|---|---|---|
| M0 | 6 weeks | 8 weeks | 12 weeks |
| R1 | 10 weeks | 12 weeks | 16 weeks |
| R2 | 6 weeks | 8 weeks | 12 weeks |
| R3 | 6 weeks | 8 weeks | 12 weeks |
| R4 | 8 weeks | 10 weeks | 14 weeks |
| R5 | 4 weeks | 6 weeks | 8 weeks |
| **Total to R5** | **40 weeks** | **52 weeks** | **74 weeks** |

---

## Go/No-Go Gates

| Gate | Criteria | If Failed |
|---|---|---|
| **M0 Gate** | All 5 prototypes pass | Pivot tech stack (ADR), re-plan |
| **R1 Gate** | Offline, crash, portability tests pass | Extend R1, cut scope to minimum viable |
| **R2 Gate** | Connector test passes | Defer auto-layout/Mermaid to R3 |
| **R3 Gate** | Shared records sync verified | Defer Timeline to R4 |
| **R4 Gate** | UC1 + UC4 complete | Defer Search/Templates to R5 |
| **R5 Gate** | Prototype plays offline | Defer recording to R6 |