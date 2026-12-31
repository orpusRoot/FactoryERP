# Risk Register — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Risk Scoring

**Impact**: Critical / High / Medium / Low
**Likelihood**: Almost Certain / Likely / Possible / Unlikely / Rare
**Risk Level** = Impact × Likelihood

| Impact \ Likelihood | Almost Certain | Likely | Possible | Unlikely | Rare |
|---|---|---|---|---|---|
| Critical | 🔴 Critical | 🔴 Critical | 🟠 High | 🟡 Medium | 🟡 Medium |
| High | 🔴 Critical | 🟠 High | 🟠 High | 🟡 Medium | 🟢 Low |
| Medium | 🟠 High | 🟠 High | 🟡 Medium | 🟢 Low | 🟢 Low |
| Low | 🟡 Medium | 🟡 Medium | 🟢 Low | 🟢 Low | 🟢 Low |

---

## Risk Register

| ID | Risk | Category | Impact | Likelihood | Level | Owner | Mitigation | Trigger | Status |
|---|---|---|---|---|---|---|---|---|---|
| R-01 | Canvas performance fails at 5,000 objects (DOM/React overhead) | Technical | Critical | Likely | 🔴 **Critical** | Eng Lead | M0 prototype validates React Flow + virtualization; fallback: custom canvas renderer + R-tree | M0 benchmark <30fps at 5k | Open |
| R-02 | Arabic RTL breaks in SVG/PDF export (font shaping, BiDi) | Technical | High | Likely | 🟠 **High** | Eng Lead | M0 validates export pipeline with HarfBuzz shaping; bundle Noto Sans Arabic; test all export paths | M0 export visual regression | Open |
| R-03 | SQLite corruption / WAL mode failure on crash/power loss | Technical | Critical | Possible | 🟠 **High** | Eng Lead | WAL mode + fsync=FULL; autosave transactions; pre-migration backups; snapshots every 50 edits; chaos testing | Power loss during write | Open |
| R-04 | Electron security vulnerability (RCE via IPC, preload, CSP bypass) | Security | Critical | Possible | 🟠 **High** | Eng Lead | Context isolation, sandbox, no Node in renderer, typed IPC allowlist, CSP, input validation, dependency audit | New Electron CVE | Open |
| R-05 | Full scope too large for single builder (49 P0/P1 requirements) | Schedule | High | Almost Certain | 🔴 **Critical** | Product Owner | Release-based delivery (R1-R6); R1 alone usable; defer P2; weekly scope review | Milestone slip >2 weeks | Open |
| R-06 | React Flow + Tiptap + perfect-freehand integration conflicts (event routing, z-order, focus) | Technical | High | Likely | 🟠 **High** | Eng Lead | M0 prototype integrates all three; define event priority: Tiptap (editing) > perfect-freehand (inking) > React Flow (selection); isolate focus scopes | M0 integration test | Open |
| R-07 | Autosave 2s target missed under load (IPC serialization, DB contention) | Technical | High | Possible | 🟡 **Medium** | Eng Lead | Batch writes; debounce 500ms; background writer queue; measure in M0; if missed, relax to 5s with user notice | M0 autosave benchmark | Open |
| R-08 | .lboard import/export round-trip fails (version skew, asset refs, schema drift) | Technical | High | Possible | 🟡 **Medium** | Eng Lead | Schema version in file; migration on import; asset hash verification; golden master tests per release | R1 import test | Open |
| R-09 | Memory exceeds 1GB at 5,000 objects (React overhead, image decoding, undo stack) | Technical | High | Likely | 🟠 **High** | Eng Lead | Virtualization; LOD; object pooling; limit undo to 200 compressed commands; weak refs for off-screen; profile in M0 | M0 memory benchmark | Open |
| R-10 | Library license change / abandonment (React Flow, Tiptap, perfect-freehand, elkjs, PDF.js) | Legal | Medium | Unlikely | 🟢 **Low** | Eng Lead | Pin versions; vendor critical deps; monitor GitHub; MIT licenses stable; have fork plan | License change notice | Open |
| R-11 | Windows Ink / Pointer Events pressure not working on user hardware | Technical | Medium | Possible | 🟡 **Medium** | Eng Lead | Test on Wacom, Surface, iPad Sidecar, Huion; fallback: pressure=1.0; document supported devices | M0 pen test | Open |
| R-12 | PDF.js fails on complex PDFs (fonts, CJK, forms, large files) | Technical | Medium | Likely | 🟡 **Medium** | Eng Lead | Lazy page rendering; fallback raster at 150 DPI; user notification "Simplified rendering"; test corpus 50 PDFs | R4 PDF import test | Open |
| R-13 | Mermaid import incomplete (only flowcharts editable, others as images) | Technical | Low | Almost Certain | 🟡 **Medium** | Eng Lead | Document limitation clearly; P2: expand converter; user can edit image as object | R2 Mermaid test | Open |
| R-14 | Shared records sync bug (PL-5) causes data divergence across views | Technical | High | Possible | 🟡 **Medium** | Eng Lead | Single source of truth (PlanningStore); reactive derived views; integration test: edit in each view → verify all; conflict resolution logged | R3 planning test | Open |
| R-15 | Accessibility gaps (keyboard traps, missing ARIA, contrast failures) | Quality | High | Possible | 🟡 **Medium** | Eng Lead | Axe-core in CI; manual keyboard audit per release; contrast tokens in design system; WCAG AA checklist | R1 a11y audit | Open |
| R-16 | Full-text search (WS-7) slow or inaccurate for Arabic | Technical | Medium | Possible | 🟡 **Medium** | Eng Lead | FTS5 + custom tokenizer; benchmark index size/speed; defer to R4; simple prefix match for R1-R3 | R4 search benchmark | Open |
| R-17 | Board load >2s at 5,000 objects (deserialization, hydration, layout) | Technical | High | Likely | 🟠 **High** | Eng Lead | Lazy hydration; background parsing; virtualization; precomputed layout cache; M0 benchmark | M0 load benchmark | Open |
| R-18 | Connector routing performance (elbow/curved) degrades with many connectors | Technical | Medium | Likely | 🟡 **Medium** | Eng Lead | Spatial index for connectors; incremental routing; cache paths; simplify at low zoom | M0 connector benchmark | Open |
| R-19 | Undo/redo memory bloat (200 steps × large board state) | Technical | Medium | Possible | 🟡 **Medium** | Eng Lead | Command compression (deltas only); limit payload size; discard off-screen commands; test 200 steps at 5k objects | M0 undo benchmark | Open |
| R-20 | Copy/paste between boards loses data (connectors, records, styles) | Technical | Medium | Possible | 🟡 **Medium** | Eng Lead | Custom MIME with full object graph; test matrix: all types × intra/inter-board; fallback to .lboard fragment | R1 copy/paste test | Open |
| R-21 | Frame nesting / group hierarchy bugs (z-index, hit-testing, drag) | Technical | Medium | Likely | 🟡 **Medium** | Eng Lead | Recursive hit-test; z-index per hierarchy level; test 5-level nesting; M0 frame stress test | M0 frame test | Open |
| R-22 | Large asset handling (100MB+ PDF, 4K images) causes OOM or UI freeze | Technical | Medium | Possible | 🟡 **Medium** | Eng Lead | Streaming decode; downsample for canvas; worker for thumbnail; asset size limit config; progress UI | R1 asset test | Open |
| R-23 | Offline test environment not truly isolated (background services, Windows Update) | Quality | Medium | Likely | 🟡 **Medium** | Eng Lead | Test script disables adapters via `netsh`; verify zero outbound with Wireshark; CI runs in clean VM | R1 offline test | Open |
| R-24 | Installer fails on clean Windows (missing WebView2, VC++ runtime, permissions) | Deployment | High | Possible | 🟡 **Medium** | Eng Lead | Electron-builder with NSIS; bundle WebView2 bootstrapper; test on clean VM (Win10 1903, Win11 22H2); code sign | R1 installer test | Open |
| R-25 | User data loss during migration (schema, .lboard version, asset GC) | Data | Critical | Unlikely | 🟠 **High** | Eng Lead | Pre-migration backup (auto); .lboard version field; migration test v1→vN; asset GC only after 30d unreferenced | Migration test | Open |

---

## Risk Heat Map

```
Critical:  R-01, R-05
High:      R-02, R-03, R-04, R-06, R-09, R-14, R-17, R-25
Medium:    R-07, R-08, R-11, R-12, R-13, R-15, R-16, R-18, R-19, R-20, R-21, R-22, R-23, R-24
Low:       R-10
```

---

## Mitigation Tracking

### M0 Prototype Validates (Critical Path)
| Risk | Validation Method | Pass Criteria |
|---|---|---|
| R-01 Canvas perf | Benchmark: 5k nodes, pan/zoom/drag | ≥30fps sustained |
| R-02 Arabic export | Visual regression: PNG/SVG/PDF | Pixel-perfect vs reference |
| R-03 SQLite crash | Chaos test: kill during write burst | ≤2s data loss, DB intact |
| R-04 Electron security | Security audit checklist | 0 critical findings |
| R-06 Three-system integration | Integration test: edit + ink + select | No focus/event bugs |
| R-07 Autosave latency | Benchmark: 100 edits/sec for 30s | All persisted ≤2s |
| R-09 Memory | Profile: 5k objects, 30min session | RSS <1GB |
| R-11 Pen pressure | Test matrix: 4 devices × Windows 10/11 | Pressure 0-1 mapped |
| R-17 Board load | Benchmark: open 5k board | <2s |
| R-18 Connectors | Benchmark: 1k connectors | Route recalc <16ms |
| R-19 Undo | Benchmark: 200 steps at 5k | <100ms per undo |

### R1 Release Gates
| Risk | Gate | Criteria |
|---|---|---|
| R-08 Portability | Round-trip test | All 15 object types identical |
| R-14 Shared records | Cross-view sync test | 0 divergences in 1000 edits |
| R-15 Accessibility | Axe-core + keyboard audit | 0 violations, full keyboard |
| R-23 Offline | Network monitor test | 0 outbound requests |
| R-24 Installer | Clean VM test | Install + launch + board create |
| R-25 Migration | v1→v2 migration test | Data intact, backup exists |

### R2-R6 Ongoing
| Risk | Monitoring |
|---|---|
| R-10 Licenses | Quarterly dependency audit |
| R-12 PDF.js | Test corpus expansion per release |
| R-13 Mermaid | User feedback tracker |
| R-16 Search | Benchmark index/update/query |

---

## Contingency Plans

| Risk | If Mitigation Fails | Contingency |
|---|---|---|
| R-01 Canvas | React Flow cannot hit 30fps at 5k | Switch to custom Canvas 2D renderer + R-tree (2-3 weeks) |
| R-02 Arabic | HarfBuzz shaping fails in export | Use Canvas 2D for text → rasterize in export; accept no text selection in PDF |
| R-03 SQLite | Corruption occurs in field | Add periodic integrity check (PRAGMA integrity_check); auto-restore from snapshot |
| R-05 Scope | R1 slips >4 weeks | Cut R1 to: Dashboard, Canvas, Sticky, Shapes, Connectors, Frames, Export, Autosave — defer Records, Templates, Search |
| R-06 Integration | Event conflicts unresolvable | Separate layers: React Flow (canvas) + Tiptap (overlay portal) + perfect-freehand (own canvas) |
| R-07 Autosave | 2s unattainable | Relax to 5s with user-visible "Saving..." indicator; document as known limit |
| R-09 Memory | >1.5GB at 5k | Hard limit: 5k objects; warn at 4k; implement pagination for larger boards (P2) |

---

## Risk Review Schedule

| Cadence | Participants | Artifacts |
|---|---|---|
| Weekly (during active dev) | Eng Lead | Updated risk register, benchmark results |
| Milestone gate (M0, R1-R6) | Eng Lead + Product Owner | Gate criteria results, go/no-go |
| Monthly | All | Dependency audit, CVE scan, license check |

---

## Assumptions Underlying Risk Assessment

| Assumption | If False → Impact |
|---|---|
| Electron 30+ on Windows 10 1903+ stable | R-24, R-11 higher |
| React Flow MIT license remains | R-10 → Critical |
| SQLite WAL + fsync=FULL survives power loss | R-03 → Critical |
| User hardware: typical 2020+ CPU, 8GB+ RAM, SSD | R-01, R-09, R-17 lower |
| Single user, no concurrent editors | R-14, R-20 lower |
| Offline = no network adapters enabled | R-23 valid |
| No cloud sync ever | R-08, R-25 simpler |
| AI (R6) optional, local only | R-04 surface unchanged |

---

## Escalation Path

| Level | Trigger | Action |
|---|---|---|
| 1 | Risk level High/Critical identified | Eng Lead documents, adds mitigation, weekly review |
| 2 | Mitigation fails validation (M0/R1 gate) | Eng Lead + Product Owner: scope cut or tech pivot decision |
| 3 | Critical risk blocks release | Product Owner: accept known limitation with documented workaround OR delay release |
| 4 | Data loss risk realized (R-03, R-25) | Immediate: stop release, user communication, hotfix, postmortem |