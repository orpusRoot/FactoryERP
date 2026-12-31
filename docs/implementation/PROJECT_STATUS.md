# Project Status — OnePillar

Version: 1.1
Date: 2026-12-31

---

## Current Status

| Phase | Status | Progress | Notes |
|---|---|---|---|
| **Discovery** | ✅ Complete | 100% | All 8 deliverables done |
| **Research** | ✅ Complete | 100% | All 5 research areas done |
| **Architecture** | ✅ Complete | 100% | All 8 C4/views + 10 ADRs done |
| **Design System** | ✅ Complete | 100% | All 9 deliverables done |
| **UX Design** | ✅ Complete | 100% | All 4 deliverables done |
| **Foundation Validation (M0)** | ⚠️ Blocked | 0% | 5 prototypes need fixes + Foundation Phase 0 |
| **Implementation** | ⏳ Planned | 0% | R1-R5 planned |

**Overall**: 42/43 discovery/planning tasks complete (98%)

---

## Completed Deliverables

### Discovery (8/8)
- ✅ PRODUCT_DISCOVERY.md
- ✅ REQUIREMENTS_SPECIFICATION.md
- ✅ REQUIREMENTS_TRACEABILITY.md
- ✅ DOMAIN_MODEL.md
- ✅ USER_JOURNEYS.md
- ✅ OPEN_QUESTIONS.md
- ✅ RISK_REGISTER.md

### Research (5/5)
- ✅ RESEARCH_CANVAS_TECHNOLOGIES.md
- ✅ RESEARCH_ARABIC_RTL.md
- ✅ RESEARCH_SQLITE_AUTOSAVE.md
- ✅ RESEARCH_ELECTRON_SECURITY.md
- ✅ 10 ADRs (ADR-0001 through ADR-0010)

### Architecture (8/8)
- ✅ C4_CONTEXT.md
- ✅ C4_CONTAINER.md
- ✅ C4_COMPONENTS.md
- ✅ DATA_ARCHITECTURE.md
- ✅ SECURITY_ARCHITECTURE.md
- ✅ RUNTIME_ARCHITECTURE.md
- ✅ DEPLOYMENT_ARCHITECTURE.md
- ✅ PERFORMANCE_ARCHITECTURE.md

### Design System (9/9)
- ✅ DESIGN_PRINCIPLES.md
- ✅ VISUAL_DIRECTION.md
- ✅ DESIGN_TOKENS.md
- ✅ COLOR_SYSTEM.md
- ✅ TYPOGRAPHY.md
- ✅ THEMING.md
- ✅ COMPONENT_SPECIFICATION.md
- ✅ ICONOGRAPHY.md
- ✅ ACCESSIBILITY_GUIDELINES.md

### UX Design (4/4)
- ✅ INFORMATION_ARCHITECTURE.md
- ✅ USER_FLOWS.md
- ✅ WIREFRAMES.md
- ✅ INTERACTION_DESIGN.md

### Foundation Validation - M0 Prototypes (5/5 Defined)
- ✅ CANVAS_PERFORMANCE_PROTOTYPE.md
- ✅ ARABIC_EDITING_PROTOTYPE.md
- ✅ SQLITE_AUTOSAVE_PROTOTYPE.md
- ✅ CRASH_RECOVERY_PROTOTYPE.md
- ✅ EXPORT_RENDERING_PROTOTYPE.md

### Implementation Plan (4/4)
- ✅ MILESTONE_BREAKDOWN.md
- ✅ DEPENDENCY_GRAPH.md
- ✅ TASK_BREAKDOWN.md
- ✅ PROJECT_STATUS.md (this file)

---

## Open Questions Requiring Decisions

| # | Question | Impact | Urgency | Owner | Status |
|---|---|---|---|---|---|
| Q1 | Font bundling: Noto Sans Arabic + Inter (OFL) | High | Before M0 | Product + Eng | ✅ Resolved: Bundle both (OFL) |
| Q2 | Update mechanism: Opt-in check + Winget | High | Before R1 | Product | ⏳ |
| Q3 | Clipboard format: Custom MIME + HTML fallback | Medium | Before R1 | Eng | ⏳ |
| Q4 | Asset deduplication: Full (content-addressed) | Medium | Before R1 | Eng | ⏳ |
| Q5 | Schema migration: Auto-backup + sequential | High | Before R1 | Eng | ⏳ |
| Q6 | Arabic search: FTS5 + custom tokenizer | Medium | Before R4 | Eng | ⏳ |
| Q7 | Pen pressure: Pointer Events only (M0) | High | Before M0 | Eng | ✅ Resolved: Pointer Events |
| Q8 | Canvas virtualization: React Flow + custom LOD | High | Before M0 | Eng | ✅ Resolved: React Flow built-in + LOD |
| Q9 | Min Windows version: Win10 1903+ | Medium | Before M0 | Product | ✅ Resolved: Win10 1903+ |
| Q10 | PDF annotation model: Overlay only (R4) | Medium | Before R4 | Product + Eng | ⏳ |

---

## M0 Readiness Review Findings (v1.1 - 2026-12-31)

**Status**: ⚠️ **BLOCKING ISSUES** - 5 prototype specs have implementation errors verified against official documentation

### Critical Issues by Prototype

| Prototype | Blocking Issues |
|---|---|
| **Canvas Performance** | - `useNode()` vs `useNodesData()` confusion: `useNode(id)` returns node object, `useNodesData(id)` subscribes to data changes only<br>- Object pooling with `React.ReactElement` impossible — React elements are immutable<br>- LOD system not integrated with React Flow's `onlyRenderVisibleElements`<br>- `performance.memory` / `getRSS()` unavailable in renderer process |
| **Arabic Editing** | - `detectDirection()`: character-counting is wrong — use `bidi-shaper.detectDirection()` (UAX #9)<br>- `pdf-lib.drawGlyphs()` **does not exist** — pdf-lib only has `drawText()`<br>- HarfBuzz returns glyphs in visual RTL order; pdf-lib expects logical order → need manual positioning<br>- Tiptap referenced but explicitly out of scope for M0 |
| **SQLite Autosave** | - `db` reference missing in AutosaveWriter class<br>- `debounceTimers` Map used before declaration<br>- `executeOperation()` not defined as class method<br>- `window.onePillar.invoke` preload API undefined (needs `contextBridge`) |
| **Crash Recovery** | - `fs.promises.sync()` **does not exist** — use `fs.promises.fsync()` on FileHandle<br>- `currentBoardId`, `executeOperation`, `hashData` undefined<br>- `restoreFromSnapshot`, `restoreFromBackup` not implemented<br>- Test helpers (`waitForReady`, `invoke`, `spawnApp`) undefined |
| **Export Rendering** | - 20+ functions used but not defined (`renderShapeSVG`, `buildConnectorPath`, etc.)<br>- `pdf-lib.drawSVGPath`, `drawGlyphs` don't exist<br>- `layout` variable out of scope in `drawConnectorPDF`<br>- No font subsetting implementation with `fontkit` |

### Cross-Cutting Missing Foundation
1. No monorepo structure
2. No Electron app skeleton
3. No shared types package (`@onepillar/domain`)
4. No design token build pipeline
5. No CI/CD pipeline
6. No preload IPC contracts

**Action**: Created `M0_EXECUTION_PLAN.md` v1.1 with Phase 0 Foundation (2 weeks) + corrected parallel workstreams (4 weeks) + integration (2 weeks). All technical approaches verified against official documentation.

---

## M0 Revised Execution Plan (v1.1) Summary

### Phase 0: Foundation (Week 1-2) — SEQUENTIAL
- F0.1-F0.9: Monorepo, TypeScript, Vite/esbuild, Electron security, `@onepillar/domain`, `@onepillar/design-tokens`, token build, IPC contracts (`contextBridge`), CI/CD

### Phase 1: Parallel Prototypes (Week 2-6) — ISOLATED WORKTREES
- WS-1: Canvas Performance (React Flow per-ID hooks, built-in virtualization, Main-process R-tree)
- WS-2: Arabic Editing (FontFace + BiDi worker + HarfBuzz WASM, async LRU cache, `bidi-shaper.detectDirection()`)
- WS-3: SQLite Autosave + Crash Recovery (WAL+FULL, debounced batch writer, `fsync` for power loss, snapshot service)
- WS-4: Export Rendering (starts Week 3, needs WS-1 layout + WS-2 shaped cache, PNG/SVG/PDF with font subsetting)

### Phase 2: Integration & Validation (Week 6-8)
- V1: Cross-prototype integration tests
- V2: Full chaos suite
- V3: Visual regression baselines
- V4: Benchmark validation
- V5: Go/No-go decision documentation

---

## Risks Requiring Monitoring

| Risk | Level | Status | Mitigation |
|---|---|---|---|
| R-01: Canvas perf fails at 5k | 🔴 Critical | M0 will validate | Pivot to custom Canvas 2D (ADR-0001) |
| R-02: Arabic breaks in export | 🟠 High | M0 will validate | HarfBuzz + font embedding; PDF fallback: rasterized PNG |
| R-03: SQLite corruption | 🟠 High | M0 will validate | WAL + FULL + snapshots |
| R-04: Electron security | 🟠 High | Architecture done | Max isolation config |
| R-05: Scope too large | 🔴 Critical | Phased delivery | R1 minimum viable |
| R-06: Three-system integration | 🟠 High | M0 will test | Event priority defined |
| R-07: Autosave 2s missed | 🟡 Medium | M0 will benchmark | Batch + queue |
| R-08: Import/export round-trip | 🟡 Medium | R1 gate test | Golden master tests |
| R-09: pdf-lib Arabic RTL numbers | 🟠 High | M0 will validate | Verified issue #1450; test reverse runs vs raster |
| R-10: Single engineer parallel | 🔴 Critical | Workstreams sequential in execution | Calendar parallel only |

---

## Next Actions (Priority Order)

### Phase 0: Foundation (Week 1-2) — SEQUENTIAL, REQUIRED
1. [ ] **F0.1**: Initialize monorepo with npm workspaces
2. [ ] **F0.2**: Configure TypeScript (strict, project refs)
3. [ ] **F0.3**: Set up Vite (renderer) + esbuild (main/preload)
4. [ ] **F0.4**: Electron security config (CSP, sandbox, context isolation)
5. [ ] **F0.5**: Create `@onepillar/domain` package (types, Zod schemas)
6. [ ] **F0.6**: Create `@onepillar/design-tokens` package (build script)
7. [ ] **F0.7**: Design token build pipeline (JSON → CSS vars + TS)
8. [ ] **F0.8**: Preload IPC contract definitions (`contextBridge`)
9. [ ] **F0.9**: CI/CD pipeline (typecheck, test, build)

### Phase 1: Parallel Prototypes (Week 2-6) — PARALLEL WHERE SAFE
10. [ ] **WS-1**: Canvas Performance (4 weeks) - isolated worktree
11. [ ] **WS-2**: Arabic Editing (4 weeks) - isolated worktree
12. [ ] **WS-3**: SQLite Autosave + Crash Recovery (4 weeks) - isolated worktree
13. [ ] **WS-4**: Export Rendering (4 weeks, starts Week 3) - isolated worktree

### Phase 2: Integration & Validation (Week 6-8)
14. [ ] **V1**: Run all benchmarks on target hardware
15. [ ] **V2**: Cross-prototype integration tests
16. [ ] **V3**: Chaos test suite execution
17. [ ] **V4**: Visual regression baseline capture
18. [ ] **V5**: Go/No-go decision documentation

---

## Milestone Timeline (Target)

| Milestone | Target Start | Target End | Duration | Status |
|---|---|---|---|---|
| M0: Technical Validation | 2026-12-31 | 2027-02-25 | 8 weeks | ⚠️ Blocked |
| R1: Core Board | 2027-02-26 | 2027-05-21 | 12 weeks | ⏳ Planned |
| R2: Diagrams | 2027-05-22 | 2027-07-16 | 8 weeks | ⏳ Planned |
| R3: Planning | 2027-07-17 | 2027-09-10 | 8 weeks | ⏳ Planned |
| R4: Study & Facilitation | 2027-09-11 | 2027-11-19 | 10 weeks | ⏳ Planned |
| R5: Prototyping | 2027-11-20 | 2027-12-31 | 6 weeks | ⏳ Planned |
| **R5 Complete** | | **2027-12-31** | **52 weeks** | |

---

## Resource Requirements

| Resource | Specification | Status |
|---|---|---|
| **Engineer** | 1 full-stack (TypeScript, React, Electron, Node.js) | ✅ Assigned |
| **OS** | Windows 10/11 for dev + testing | ✅ Available |
| **Hardware** | 16GB RAM, SSD, dedicated GPU recommended | ✅ Available |
| **Fonts** | Noto Sans Arabic Variable + Inter Variable (OFL) | 🔄 Need download |
| **Certificates** | EV Code Signing (for installer) | 🔄 Need procurement |
| **CI/CD** | GitHub Actions (Windows runners) | ✅ Available |
| **Design** | Figma (for design system sync) | ✅ Available |

---

## Definition of Done (Per Milestone)

### M0 Done
- [ ] All 5 prototypes pass success criteria
- [ ] Go/No-go decision documented
- [ ] Technical stack confirmed

### R1 Done
- [ ] Offline test passes (0 outbound requests)
- [ ] Crash test passes (≤2s data loss)
- [ ] Portability test passes (round-trip identical)
- [ ] Connector test passes (no detachment)
- [ ] Arabic test passes (editor + exports)
- [ ] Performance: 60fps@1k, 30fps@5k, load<2s, mem<1GB
- [ ] Installer works on clean Win10/11 VM

### R2 Done
- [ ] All 4 diagram libraries functional
- [ ] Mind map keyboard + auto-layout works
- [ ] Auto-layout (tree/layered) works
- [ ] Mermaid import (flowchart→native, others→image)
- [ ] Connector stress test passes

### R3 Done
- [ ] Kanban: columns, drag-drop, WIP, filters
- [ ] Table: sort, filter, group, inline edit, CSV
- [ ] Timeline: scales, drag dates, dependencies
- [ ] **Cross-view sync verified** (edit anywhere → all update)

### R4 Done
- [ ] Documents: all block types, formatting, RTL
- [ ] PDF: import, annotate, export annotated
- [ ] Links: create, navigate, broken detection
- [ ] Comments: pins, threads, resolve, export
- [ ] Presentation: frames→slides, nav, laser
- [ ] Templates: 5 built-in + custom
- [ ] Voting + Timer functional
- [ ] Search: cross-board, Arabic, snippets

### R5 Done
- [ ] Wireframe kit with low-fi shapes
- [ ] Clickable prototypes with hotspots
- [ ] Local recording (screen+mic → MP4)
- [ ] Prototype player with playback

---

## Communication Plan

| Cadence | Format | Participants | Purpose |
|---|---|---|---|
| Daily | Standup (async) | Engineer | Progress, blockers |
| Weekly | Sync (30 min) | Engineer + Product Owner | Milestone progress, decisions |
| Bi-weekly | Demo | Engineer + Product Owner | Working software review |
| Milestone Gate | Review (60 min) | Engineer + Product Owner | Go/No-go decision |
| Monthly | Retrospective | Engineer | Process improvement |

---

## Documentation Maintenance

| Document | Update Frequency | Owner |
|---|---|---|
| PROJECT_STATUS.md | Weekly | Engineer |
| MILESTONE_BREAKDOWN.md | Per milestone | Engineer |
| TASK_BREAKDOWN.md | Per sprint | Engineer |
| RISK_REGISTER.md | Bi-weekly | Engineer |
| OPEN_QUESTIONS.md | As needed | Product + Engineer |
| ADRs | Per decision | Engineer |

---

## M0 Verification Summary (v1.1)

### Official Documentation Consulted

| Library | Version | Key References |
|---|---|---|
| `@xyflow/react` | v12+ | https://reactflow.dev/api-reference/hooks/use-node, useNodesData |
| `pdf-lib` | latest | https://github.com/Hopding/pdf-lib/issues/1450 (RTL numbers reversed) |
| `harfbuzzjs` | latest | https://github.com/drnachio/postext/issues/380 (glyph visual order) |
| `bidi-shaper` | latest | https://www.npmjs.com/package/bidi-shaper (detectDirection UAX #9) |
| `better-sqlite3` | latest | https://github.com/WiseLibs/better-sqlite3 (WAL, backup API) |
| Electron | 30.x | https://www.electronjs.org/docs/latest/tutorial/context-isolation |
| Node.js | 20+ | https://nodejs.org/api/fs.html#filehandlepromises (fsync) |

### Remaining Unresolved Questions

| # | Question | Impact | Decision Needed By |
|---|---|---|---|
| U1 | PDF Arabic fallback: manual glyph positioning vs rasterized PNG | High | Week 3 (WS-2 PDF export) |
| U2 | Spatial index: Main process vs Renderer Worker | Medium | Week 3 (WS-1.6) |
| U3 | Visual regression tool: pixelmatch vs playwright | Low | Week 4 (WS-4.6) |
| U4 | Benchmark hardware: exact CPU/GPU spec for "target hardware" | Medium | Week 1 (F0.1) |
| U5 | Font subsetting: per-export vs shared subset cache | Low | Week 3 (WS-4.4) |

### Decisions Requiring Product Owner Approval

| # | Decision | Options | Recommendation |
|---|---|---|---|
| D1 | Minimum Windows version for M0 benchmarks | Win10 1903+ / Win11 only | Win10 1903+ (matches PRD) |
| D2 | PDF Arabic quality vs performance tradeoff | Perfect glyph positioning (slow) / Raster fallback (fast, lower quality) | Prototype both in Week 3, decide by data |
| D3 | Visual regression threshold | 0% / 0.1% / 0.5% pixel diff | 0.1% (industry standard) |
| D4 | M0 timeline extension if prototypes fail | Extend 2 weeks / Pivot immediately | Pivot immediately (ADR documented) |

---

## Sign-Off

**Product Owner**: _________________________ Date: ___________

**Engineering Lead**: _________________________ Date: ___________

**Status**: Ready for Phase 0 Foundation start. Plan v1.1 technically verified against official documentation.