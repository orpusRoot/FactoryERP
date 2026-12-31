# Requirements Traceability Matrix — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Traceability: Requirement → Design → Architecture → Implementation → Test → Release

### Legend
- **Design**: UX flow, wireframe, component spec, design token
- **Architecture**: C4 component, data model, ADR, module interface
- **Implementation**: Source file(s), module, class, function
- **Test**: Unit, integration, e2e, performance, manual checklist
- **Release**: Milestone where verified (M0, R1–R6)

---

## WS — Workspace & Files

| Req | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|
| WS-1 | Dashboard wireframe, BoardCard component, FolderTree component | C4: Workspace Management component; BoardRepository interface | `apps/desktop/src/features/workspace/` DashboardView, BoardList, FolderTree, BoardService | e2e: create/rename/duplicate/delete/folder/tag/favorite; unit: BoardService | R1 |
| WS-2 | Autosave indicator (toast/status) | ADR-0002: Autosave Architecture; Data: Transaction boundary; Runtime: IPC autosave channel | `packages/infrastructure/src/persistence/` AutosaveManager, DatabaseWriter, IPC handlers | Chaos: kill during edit burst; verify ≤2s loss; unit: AutosaveManager debounce | M0, R1 |
| WS-3 | Trash panel wireframe, TrashItem component | C4: Workspace Management; Data: Board.trashedAt, TrashRepository | `apps/desktop/src/features/workspace/trash/` TrashView, TrashService | e2e: delete→trash→restore; auto-purge 30d; unit: TrashService | R1 |
| WS-4 | VersionHistory panel, VersionItem, DiffViewer | C4: Workspace Management; Data: Snapshot entity, SnapshotRepository | `apps/desktop/src/features/workspace/history/` VersionHistoryView, SnapshotService | e2e: auto-snapshot, named version, restore; unit: SnapshotService delta | R1 |
| WS-5 | Export/Import dialogs, Progress indicator | C4: Import/Export subsystem; Data: .lboard schema (JSON + assets); ADR-0003: Portability Format | `packages/application/src/import-export/` BoardExporter, BoardImporter, LBoardFormat | e2e: round-trip all object types; unit: schema validation, streaming large files | R1 |
| WS-6 | Export dialog, Format options, Preview | C4: Export/Import; ADR-0004: Vector/Raster Export Pipeline | `packages/application/src/export/` PngExporter, SvgExporter, PdfExporter, FontEmbedder | e2e: PNG/SVG/PDF export selection/frame/board; visual regression; Arabic export | R1 |
| WS-7 | Search input, Results view, Highlighting | C4: Search component; Data: FTS5 virtual table, Arabic tokenizer | `packages/infrastructure/src/search/` SearchIndexer, SearchService, ArabicTokenizer | e2e: cross-board search Arabic/English; unit: tokenizer, ranking; perf: index update <2s | R4 |
| WS-8 | Backup settings, Schedule picker, Restore wizard | C4: Backup subsystem; Runtime: Scheduler (node-cron or OS task) | `packages/application/src/backup/` BackupScheduler, BackupService, RestoreService | e2e: scheduled backup, incremental, restore; unit: scheduler, integrity check | R4 |

---

## CV — Canvas & Editing

| Req | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|
| CV-1 | Viewport controls wireframe, Minimap component, ZoomControls | C4: Canvas Engine; Performance: Viewport culling, Spatial index (R-tree) | `apps/desktop/src/features/canvas/` CanvasViewport, Minimap, ZoomController, SpatialIndex | Perf: 60fps 1k, 30fps 5k; e2e: zoom/pan/minimap nav; unit: coordinate transform | M0, R1 |
| CV-2 | Selection marquee, Transform handles, Align/Distribute toolbar | C4: Canvas Engine; Component: SelectionManager, TransformEngine | `apps/desktop/src/features/canvas/` SelectionManager, TransformEngine, AlignDistribute | e2e: multi-select, move, resize, rotate, align, distribute, snap; unit: geometry | R1 |
| CV-3 | History panel, Undo/Redo buttons | C4: Canvas Engine; ADR-0005: Command Pattern for Undo/Redo | `packages/shared/src/commands/` CommandManager, Command[], CanvasCommand | e2e: 200 steps, grouped ops, cross-board; unit: command exec/undo, memory | R1 |
| CV-4 | Clipboard integration, Paste placement logic | C4: Canvas Engine; IPC: clipboard bridge | `apps/desktop/src/features/canvas/` ClipboardService, PasteStrategy | e2e: copy/paste intra/inter-board, OS image/text; unit: serialization, MIME types | R1 |
| CV-5 | Layers panel, Group/Ungroup, Lock overlay | C4: Canvas Engine; Data: Item.parentId, Item.locked, Z-index manager | `apps/desktop/src/features/canvas/` LayerManager, GroupService, LockService | e2e: group/ungroup, lock, z-order, layers panel; unit: hierarchy, z-index | R1 |
| CV-6 | Arabic test matrix, RTL test components | ADR-0006: Arabic/RTL Architecture; Design: Typography tokens, BiDi test cases | `packages/shared/src/i18n/` BiDiUtils, ArabicShaper, RtlTextComponent; Font bundle | e2e: mixed text in all objects + export; unit: UAX#9 algorithm, shaping; visual regression | M0, R1 |
| CV-7 | Theme toggle, Theme provider, Token mapping | Design: Design Tokens, Color System, Theming; Architecture: ThemeContext | `packages/ui/src/theme/` ThemeProvider, tokens.css, useTheme hook | e2e: light/dark/system, instant switch, canvas colors independent; unit: token resolution | R1 |
| CV-8 | Command palette UI, Shortcuts editor | C4: Application shell; Component: CommandRegistry, ShortcutManager | `packages/ui/src/command-palette/` CommandPalette, ShortcutEditor, CommandRegistry | e2e: open, search, execute, shortcuts; unit: registry, conflict detection | R4 |

---

## OB — Objects & Brainstorming

| Req | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|
| OB-1 | StickyNote component, Color picker, Auto-fit logic | C4: Object Management; Component: StickyNoteNode (React Flow custom node) | `apps/desktop/src/features/objects/sticky/` StickyNoteNode, StickyNoteToolbar, AutoFitText | e2e: create, color, auto-fit, Tab→new, duplicate, delete; unit: auto-fit algorithm | R1 |
| OB-2 | Shape library, Pen tool, Highlighter, Eraser, Tool rail | C4: Object Management; Component: ShapeNode, FreehandNode, PenTool, EraserTool | `apps/desktop/src/features/objects/drawing/` ShapeNode, FreehandNode (perfect-freehand), PenTool, HighlighterTool, EraserTool | e2e: all tools, pressure, smoothing, eraser modes; unit: stroke simplification, anchor points | R1 |
| OB-3 | Frame component, Frame list panel, Navigation | C4: Object Management; Component: FrameNode, FrameListPanel | `apps/desktop/src/features/objects/frame/` FrameNode, FrameListPanel, FrameNavigation | e2e: create, title, move content, nest, order list, zoom to, export slide; unit: hierarchy | R1 |
| OB-4 | Bulk paste handler, Grid layout | C4: Object Management; Component: BulkPasteStrategy | `apps/desktop/src/features/objects/sticky/` BulkPasteHandler | e2e: paste lines→notes, grid/column layout; unit: line parsing, layout | R4 |
| OB-5 | Cluster action, Voting UI, Timer component | C4: Facilitation subsystem; Component: ClusterService, VotingService, TimerComponent | `apps/desktop/src/features/facilitation/` ClusterService, VotingService, TimerComponent | e2e: cluster by color/tag, vote, ranked results, timer; unit: clustering algorithm | R4 |

---

## DG — Diagrams & Mind Maps

| Req | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|
| DG-1 | Connector types, Anchor points, Reroute handles | C4: Connector Engine; Component: ConnectorEdge (React Flow custom edge), AnchorManager | `apps/desktop/src/features/diagrams/connector/` ConnectorEdge, AnchorManager, ConnectorRouter | e2e: straight/elbow/curved, anchor binding, move→update, group→update; unit: routing algos | R2 |
| DG-2 | Arrowhead picker, Label editor, Style panel | C4: Connector Engine; Component: ConnectorStylePanel | `apps/desktop/src/features/diagrams/connector/` ConnectorStylePanel, ArrowheadTypes | e2e: arrowheads, labels, line styles; unit: style serialization | R2 |
| DG-3 | Shape palette per diagram type, Search | C4: Object Management; Component: DiagramLibrary, ShapeRegistry | `apps/desktop/src/features/diagrams/library/` DiagramLibrary, ShapeRegistry, PaletteSearch | e2e: all 4 libraries, search, drag to canvas; unit: shape metadata, anchors | R2 |
| DG-4 | Mind map node, Keyboard handler, Auto-layout | C4: Diagram Engine; Component: MindMapNode, MindMapController, ElkLayout | `apps/desktop/src/features/diagrams/mindmap/` MindMapNode, MindMapController, ElkLayoutAdapter | e2e: Tab/Enter children/siblings, collapse, auto-layout, drag reparent; unit: layout | R2 |
| DG-5 | Layout action, Options dialog | C4: Diagram Engine; Component: LayoutService (elkjs) | `apps/desktop/src/features/diagrams/layout/` LayoutService, LayoutOptionsDialog | e2e: tree/layered on selection, undoable; unit: elkjs integration, options | R2 |
| DG-6 | Mermaid import dialog, Parser, Flowchart converter | C4: Import/Export; Component: MermaidParser, FlowchartConverter | `packages/application/src/import-export/` MermaidImporter, FlowchartConverter | e2e: flowchart→native, others→image, error reporting; unit: parser, converter | R2 |

---

## PL — Planning

| Req | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|
| PL-1 | Card detail modal, Field definitions | C4: Planning System; Data: Record entity, Field schema | `packages/domain/src/planning/` Card, CardField, CardSchema | unit: field validation, schema, serialization | R3 |
| PL-2 | Kanban board, Column config, Drag-drop | C4: Planning System; Component: KanbanView, KanbanColumn, @dnd-kit | `apps/desktop/src/features/planning/kanban/` KanbanView, KanbanColumn, CardDraggable | e2e: columns, drag-drop status, WIP, quick-add, filter; unit: column config, dnd | R3 |
| PL-3 | Table view, Column config, Virtualized rows | C4: Planning System; Component: PlanningTable (TanStack Table) | `apps/desktop/src/features/planning/table/` PlanningTable, ColumnManager, FilterManager | e2e: sort, filter, group, inline edit, CSV export; unit: column types, grouping | R3 |
| PL-4 | Timeline view, Scale zoom, Dependency lines | C4: Planning System; Component: TimelineView, GanttRenderer | `apps/desktop/src/features/planning/timeline/` TimelineView, GanttRenderer, DependencyLink | e2e: scales, drag dates, dependencies, milestones; unit: date math, critical path | R3 |
| PL-5 | Reactive store, Cross-view sync | C4: Planning System; ADR-0007: Shared Record Synchronization | `packages/application/src/planning/` PlanningStore, RecordSyncEngine | e2e: edit in any view→all update; stress: concurrent edits; unit: sync engine, conflict resolution | R3 |
| PL-6 | CSV import/export wizard, Field mapper | C4: Import/Export; Component: CsvImporter, CsvExporter | `packages/application/src/import-export/` PlanningCsvImporter, PlanningCsvExporter | e2e: round-trip, mapping, errors; unit: parser, date formats, escaping | R4 |

---

## DS — Documents, Study & Presentation

| Req | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|
| DS-1 | Document node, Tiptap editor, Slash menu | C4: Document System; Component: DocumentNode, TiptapEditor, ExtensionRegistry | `apps/desktop/src/features/documents/` DocumentNode, TiptapEditor, CustomExtensions | e2e: all block types, inline format, slash commands, tables, RTL; unit: extensions, serialization | R4 |
| DS-2 | PDF import dialog, Page renderer, Annotation toolbar | C4: Document System; Component: PdfNode, PdfAnnotationLayer, PdfjsWrapper | `apps/desktop/src/features/documents/pdf/` PdfNode, PdfAnnotationLayer, PdfjsWrapper, AnnotationTools | e2e: import, pages, highlight/pen/text note, export annotated; unit: pdfjs, annotation persistence | R4 |
| DS-3 | Link creator, Link indicator, Backlinks panel | C4: Document System; Component: LinkService, LinkIndicator, BacklinksPanel | `packages/application/src/linking/` LinkService, LinkIndicator, BacklinksPanel | e2e: create links obj/frame/board/URL, navigate, broken detection; unit: link resolution | R4 |
| DS-4 | Comment pin, Thread view, Resolve toggle | C4: Document System; Component: CommentPin, CommentThread, CommentFilter | `apps/desktop/src/features/documents/comments/` CommentPin, CommentThread, CommentService | e2e: add pin, thread, resolve, filter, export; unit: comment CRUD | R4 |
| DS-5 | Presentation mode, Slide navigator, Laser pointer | C4: Presentation subsystem; Component: PresentationController, SlideNavigator | `apps/desktop/src/features/presentation/` PresentationController, SlideNavigator, LaserPointer | e2e: enter/exit, nav keys, laser, full-screen; unit: frame order, controller | R4 |
| DS-6 | Template gallery, Save as template | C4: Workspace Management; Component: TemplateGallery, TemplateService | `apps/desktop/src/features/workspace/templates/` TemplateGallery, TemplateService | e2e: built-in templates, save custom, use template; unit: template serialization | R4 |

---

## NF — Non-Functional

| Req | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|
| NF-1 | Splash screen, Loading states | ADR-0001: Startup Architecture | `apps/desktop/src/main/` AppBootstrap, Preload, MainProcess | Perf: cold start <3s SSD; e2e: startup time | M0 |
| NF-2 | Canvas virtualization, LOD rendering | ADR-0008: Canvas Performance Architecture | `apps/desktop/src/features/canvas/` VirtualizedCanvas, LODRenderer | Perf: 60fps@1k, 30fps@5k; bench: pan/zoom/drag | M0 |
| NF-3 | Lazy loading, Background parsing | ADR-0008: Canvas Performance Architecture | `apps/desktop/src/features/canvas/` BoardLoader, LazyItemFactory | Perf: board open <2s@5k; bench: load time | M0 |
| NF-4 | Memory profiling, Object pooling | ADR-0008: Canvas Performance Architecture | `packages/shared/src/performance/` ObjectPool, MemoryMonitor | Perf: RSS <1GB@5k; bench: memory over time | M0 |
| NF-5 | Network monitor test, CSP | ADR-0009: Security Architecture | `apps/desktop/src/main/` CspPolicy, NetworkInterceptor | Security: zero outbound requests verified | R1 |
| NF-6 | Sandbox config, IPC allowlist, Input validation | ADR-0009: Security Architecture | `apps/desktop/src/main/` PreloadBridge, IpcAllowlist, InputValidator | Security: Electron security checklist, pen test | M0 |
| NF-7 | Axe-core integration, Focus management, Contrast tokens | Design: Accessibility Guidelines; ADR-0010: Accessibility Architecture | `packages/ui/src/a11y/` FocusManager, AxeTestRunner, ContrastTokens | A11y: axe-core 0 violations, keyboard audit, contrast AA | R1 |
| NF-8 | Offline test suite, Network mock | ADR-0001: Startup Architecture | `tests/e2e/offline/` OfflineTestSuite | e2e: all workflows with network disabled | R1 |
| NF-9 | Chaos test harness, Kill injection | ADR-0002: Autosave Architecture | `tests/chaos/` CrashSimulator, DataLossVerifier | Chaos: kill during edit → ≤2s loss verified | M0 |
| NF-10 | Round-trip test suite, Golden masters | ADR-0003: Portability Format | `tests/integration/portability/` RoundTripTest, GoldenMasters | Integration: export→import identical for all types | R1 |

---

## Cross-Reference: Requirement → ADR

| Requirement | ADR |
|---|---|
| WS-2, NF-9 | ADR-0002: Autosave Architecture |
| WS-5, WS-6, NF-10 | ADR-0003: Portability Format |
| WS-6, CV-6 | ADR-0004: Vector/Raster Export Pipeline |
| CV-3 | ADR-0005: Command Pattern for Undo/Redo |
| CV-6, DS-1, DS-2, WS-6 | ADR-0006: Arabic/RTL Architecture |
| CV-1, CV-2, NF-2, NF-3, NF-4 | ADR-0008: Canvas Performance Architecture |
| NF-5, NF-6 | ADR-0009: Security Architecture |
| NF-7 | ADR-0010: Accessibility Architecture |
| PL-5 | ADR-0007: Shared Record Synchronization |
| NF-1 | ADR-0001: Startup Architecture |

---

## Coverage Summary

| Category | Requirements | Design | Architecture | Implementation | Test | Release |
|---|---|---|---|---|---|---|
| WS | 8 | 8 | 8 | 0 | 0 | - |
| CV | 8 | 8 | 8 | 0 | 0 | - |
| OB | 5 | 5 | 5 | 0 | 0 | - |
| DG | 6 | 6 | 6 | 0 | 0 | - |
| PL | 6 | 6 | 6 | 0 | 0 | - |
| DS | 6 | 6 | 6 | 0 | 0 | - |
| NF | 10 | 10 | 10 | 0 | 0 | - |
| **Total** | **49** | **49** | **49** | **0** | **0** | - |

*Implementation and Test columns will be populated during development.*