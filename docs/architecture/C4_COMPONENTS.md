# C4 Level 3: Component Diagrams — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Component Diagram: Main Process

```mermaid
C4Component
title Component Diagram - Main Process

Container_Boundary(main, "Main Process") {
    Component(boardService, "BoardService", "TypeScript", "CRUD, export/import, trash, versioning")
    Component(itemService, "ItemService", "TypeScript", "Canvas objects: create, update, move, group, lock")
    Component(connectorService, "ConnectorService", "TypeScript", "Connectors: create, route, update, delete")
    Component(recordService, "RecordService", "TypeScript", "Planning records: CRUD, dependencies, sync")
    Component(assetService, "AssetService", "TypeScript", "Ingest, deduplicate, ref-count, GC")
    Component(snapshotService, "SnapshotService", "TypeScript", "Auto/named snapshots, restore, purge")
    Component(searchService, "SearchService", "TypeScript", "FTS5 indexing, query, Arabic tokenizer")
    Component(settingsService, "SettingsService", "TypeScript", "App/user preferences, shortcuts, theme")
    Component(autosaveWriter, "AutosaveWriter", "TypeScript", "Debounced batch writer, transaction manager")
    Component(importExport, "ImportExportService", "TypeScript", ".lboard import/export, validation")
    Component(backupService, "BackupService", "TypeScript", "Scheduled incremental backup")
    Component(db, "Database", "better-sqlite3", "SQLite connection, migrations, WAL, checkpoints")
    Component(ipcHandlers, "IPC Handlers", "TypeScript", "23 typed handlers, Zod validation")
}

Rel(boardService, db, "SQL")
Rel(itemService, db, "SQL")
Rel(connectorService, db, "SQL")
Rel(recordService, db, "SQL")
Rel(assetService, db, "SQL (metadata)")
Rel(snapshotService, db, "SQL")
Rel(searchService, db, "SQL (FTS5)")
Rel(settingsService, db, "SQL")
Rel(autosaveWriter, db, "SQL (batch tx)")
Rel(importExport, db, "SQL")
Rel(backupService, db, "SQL (backup API)")

Rel(ipcHandlers, boardService, "Calls")
Rel(ipcHandlers, itemService, "Calls")
Rel(ipcHandlers, connectorService, "Calls")
Rel(ipcHandlers, recordService, "Calls")
Rel(ipcHandlers, assetService, "Calls")
Rel(ipcHandlers, snapshotService, "Calls")
Rel(ipcHandlers, searchService, "Calls")
Rel(ipcHandlers, settingsService, "Calls")
Rel(ipcHandlers, autosaveWriter, "Calls")
Rel(ipcHandlers, importExport, "Calls")

Rel(assetService, files, "File I/O")
Rel(importExport, files, "File I/O")
Rel(backupService, files, "File I/O")

UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

---

## Component Diagram: Renderer Process

```mermaid
C4Component
title Component Diagram - Renderer Process

Container_Boundary(renderer, "Renderer Process") {
    Component(appShell, "AppShell", "React", "Root layout, routing, providers (Theme, Commands, I18n)")
    Component(dashboard, "DashboardView", "React", "Board list, folders, tags, favorites, thumbnails")
    Component(boardView, "BoardView", "React", "Board workspace: tool rail, top bar, canvas, panels")
    
    Component_Boundary(canvas, "Canvas Engine") {
        Component(canvasViewport, "CanvasViewport", "React + xyflow", "React Flow instance, viewport, minimap, controls")
        Component(nodeRegistry, "NodeRegistry", "TypeScript", "Custom node types: Sticky, Shape, Frame, Image, PDF, Document, Freehand, MindMap")
        Component(edgeRegistry, "EdgeRegistry", "TypeScript", "Custom edge types: Straight, Elbow, Curved connectors")
        Component(selectionManager, "SelectionManager", "TypeScript", "Multi-select, marquee, transform handles")
        Component(toolController, "ToolController", "TypeScript", "Tool state: Select, Pan, Sticky, Shape, Pen, Connector, Frame")
        Component(commandManager, "CommandManager", "TypeScript", "Undo/redo (200 steps), command pattern")
    }
    
    Component_Boundary(panels, "Side Panels") {
        Component(layersPanel, "LayersPanel", "React", "Object hierarchy, z-order, lock/visibility")
        Component(framesPanel, "FramesPanel", "React", "Frame list, reorder, navigate")
        Component(propertiesPanel, "PropertiesPanel", "React", "Contextual toolbar, style editor")
        Component(libraryPanel, "LibraryPanel", "React", "Shape libraries, templates, search")
        Component(planningViews, "PlanningViews", "React", "Kanban, Table, Timeline tabs (shared records)")
    }
    
    Component_Boundary(editing, "Editing Systems") {
        Component(tiptapEditor, "TiptapEditor", "React + Tiptap", "Rich text documents, slash commands, RTL")
        Component(freehandEngine, "FreehandEngine", "TypeScript + perfect-freehand", "Pen, highlighter, eraser, pressure")
        Component(pdfViewer, "PdfViewer", "React + PDF.js", "PDF pages, text layer, annotation overlay")
        Component(mindMapEngine, "MindMapEngine", "TypeScript + elkjs", "Keyboard-driven, auto-layout")
        Component(diagramLibrary, "DiagramLibrary", "React", "Flowchart, UML, ERD, BPMN shape palettes")
    }
    
    Component_Boundary(export, "Export Pipeline") {
        Component(pngExporter, "PngExporter", "TypeScript", "Canvas → offscreen canvas → PNG (72/150/300 DPI)")
        Component(svgExporter, "SvgExporter", "TypeScript", "Nodes/edges → SVG elements, font embedding")
        Component(pdfExporter, "PdfExporter", "TypeScript + pdf-lib", "Programmatic PDF, glyph positioning, subsets")
    }
    
    Component_Boundary(infra, "Infrastructure") {
        Component(ipcClient, "IpcClient", "TypeScript", "Typed window.onePillar.invoke/on")
        Component(shapeWorker, "ShapeWorker", "Web Worker", "BiDi + HarfBuzz shaping (off main thread)")
        Component(exportWorker, "ExportWorker", "Web Worker", "Heavy export computation")
        Component(store, "AppStore", "TypeScript (Signals)", "Reactive state: boards, UI, settings")
    }
}

Rel(appShell, dashboard, "Renders")
Rel(appShell, boardView, "Renders")
Rel(boardView, canvasViewport, "Contains")
Rel(boardView, panels, "Contains")
Rel(boardView, editing, "Uses")
Rel(boardView, export, "Uses")

Rel(canvasViewport, nodeRegistry, "Renders nodes via")
Rel(canvasViewport, edgeRegistry, "Renders edges via")
Rel(canvasViewport, selectionManager, "Delegates selection")
Rel(canvasViewport, toolController, "Reads tool state")
Rel(canvasViewport, commandManager, "Records commands")

Rel(selectionManager, propertiesPanel, "Updates")
Rel(toolController, nodeRegistry, "Creates nodes")
Rel(toolController, freehandEngine, "Delegates inking")
Rel(tiptapEditor, shapeWorker, "Shapes text")
Rel(freehandEngine, shapeWorker, "N/A (no text)")
Rel(pdfViewer, shapeWorker, "Shapes annotations")
Rel(mindMapEngine, shapeWorker, "Shapes nodes")

Rel(export, pngExporter, "Uses")
Rel(export, svgExporter, "Uses")
Rel(export, pdfExporter, "Uses")
Rel(pngExporter, canvasViewport, "Reads layout")
Rel(svgExporter, canvasViewport, "Reads layout")
Rel(pdfExporter, canvasViewport, "Reads layout")

Rel(ipcClient, store, "Syncs")
Rel(shapeWorker, ipcClient, "N/A (self-contained)")

UpdateLayoutConfig($c4ShapeInRow="4", $c4BoundaryInRow="1")
```

---

## Component Details: Canvas Engine

### NodeRegistry — Custom Node Types

| Node Type | Component | Content Schema | Features |
|---|---|---|---|
| `sticky` | `StickyNoteNode` | `{text, color, autoFit}` | Auto-fit, Tab→new, color picker |
| `shape` | `ShapeNode` | `{shapeKind, stroke, fill}` | 7 shapes, stroke styles |
| `frame` | `FrameNode` | `{title, order[]}` | Nestable, navigation, export as slide |
| `image` | `ImageNode` | `{assetHash, mimeType, naturalSize}` | Lazy load, aspect ratio |
| `pdf` | `PdfNode` | `{assetHash, pageCount, currentPage, dpi}` | Page nav, annotation overlay |
| `document` | `DocumentNode` | `{tiptapJson}` | Tiptap editor, full formatting |
| `freehand` | `FreehandNode` | `{points[], pressure[], tool, color, width}` | perfect-freehand strokes |
| `mindmap` | `MindMapNode` | `{text, level, children[], collapsed}` | Keyboard create, collapse, elkjs layout |
| `connector-label` | `ConnectorLabelNode` | `{text, connectorId, offset}` | Draggable on connector |

### EdgeRegistry — Connector Types

| Type | Component | Routing |
|---|---|---|
| `straight` | `StraightEdge` | Direct line |
| `elbow` | `ElbowEdge` | Orthogonal (Manhattan) |
| `curved` | `CurvedEdge` | Bezier with control points |

All support: anchor binding, arrowheads (5 styles), labels, line styles.

---

## Component Details: Planning Views (Shared Records)

```mermaid
C4Component
title Planning Views - Shared Record Architecture

Component_Boundary(planning, "Planning System") {
    Component(planningStore, "PlanningStore", "Signals/Observable", "Single source: Map<RecordId, Record>, validation, sync")
    Component(kanbanView, "KanbanView", "React + @dnd-kit", "Columns=status, drag-drop, WIP, swimlanes")
    Component(tableView, "TableView", "React + TanStack Table", "Typed columns, sort, filter, group, inline edit")
    Component(timelineView, "TimelineView", "React + SVG", "Gantt bars, dependencies, scales, drag dates")
    Component(recordSync, "RecordSyncEngine", "TypeScript", "Derives views from store, memoized, conflict resolution")
}

Rel(planningStore, kanbanView, "Subscribes")
Rel(planningStore, tableView, "Subscribes")
Rel(planningStore, timelineView, "Subscribes")
Rel(recordSync, planningStore, "Reads")
Rel(recordSync, kanbanView, "Updates")
Rel(recordSync, tableView, "Updates")
Rel(recordSync, timelineView, "Updates")
```

---

## Component Interfaces (TypeScript)

```typescript
// packages/application/src/services/board-service.ts
interface BoardService {
  createBoard(title: string, folderId?: UUID): Promise<Board>;
  getBoard(id: UUID): Promise<Board | null>;
  listBoards(filter: BoardFilter): Promise<Board[]>;
  updateBoard(id: UUID, changes: Partial<Board>): Promise<Board>;
  trashBoard(id: UUID): Promise<void>;
  restoreBoard(id: UUID): Promise<void>;
  duplicateBoard(id: UUID): Promise<Board>;
  exportBoard(id: UUID): Promise<LBoardFile>;
  importBoard(file: LBoardFile): Promise<Board>;
}

// packages/application/src/services/item-service.ts
interface ItemService {
  createItem(boardId: UUID, type: ItemType, position: Point, content?: ItemContent): Promise<Item>;
  updateItem(id: UUID, changes: Partial<Item>): Promise<Item>;
  moveItem(id: UUID, x: number, y: number): Promise<Item>;
  resizeItem(id: UUID, width: number, height: number): Promise<Item>;
  rotateItem(id: UUID, degrees: number): Promise<Item>;
  setZIndex(id: UUID, index: number): Promise<void>;
  groupItems(itemIds: UUID[]): Promise<Item>; // returns group
  ungroupItem(groupId: UUID): Promise<Item[]>;
  lockItem(id: UUID): Promise<void>;
  deleteItem(id: UUID): Promise<void>;
}

// packages/application/src/services/connector-service.ts
interface ConnectorService {
  createConnector(boardId: UUID, source: ConnectorEnd, target: ConnectorEnd, style?: ConnectorStyle): Promise<Connector>;
  updateConnector(id: UUID, changes: Partial<Connector>): Promise<Connector>;
  recalculatePath(connectorId: UUID): Promise<void>;
  deleteConnector(id: UUID): Promise<void>;
}

// packages/application/src/services/record-service.ts
interface RecordService {
  createRecord(boardId: UUID, fields: RecordFields): Promise<Record>;
  updateRecord(id: UUID, fields: Partial<RecordFields>): Promise<Record>;
  deleteRecord(id: UUID): Promise<void>;
  addDependency(recordId: UUID, dependsOnId: UUID): Promise<void>;
  removeDependency(recordId: UUID, dependsOnId: UUID): Promise<void>;
  getRecordsForBoard(boardId: UUID): Promise<Record[]>;
}

// packages/application/src/services/autosave-writer.ts
interface AutosaveWriter {
  enqueue(boardId: UUID, operations: AutosaveOperation[]): void;
  flush(boardId: UUID): Promise<AutosaveResult>;
  flushAll(): Promise<void>;
}

// packages/ui/src/canvas/selection-manager.ts
interface SelectionManager {
  select(items: UUID[], mode: 'replace' | 'add' | 'remove'): void;
  selectMarquee(rect: Rect): void;
  getSelection(): UUID[];
  getTransformHandles(): TransformHandle[];
  applyTransform(transform: Transform): void;
  align(type: 'left'|'center'|'right'|'top'|'middle'|'bottom'): void;
  distribute(axis: 'horizontal' | 'vertical'): void;
}
```

---

## Cross-Component Data Flow: Connector Routing

```
1. User drags Item A (source of Connector C)
   │
2. ItemService.updateItem(A, {x, y}) → DB commit
   │
3. IPC event: item:moved { itemId: A, connectorIds: [C] }
   │
4. Renderer: ConnectorService.recalculatePath(C)
   │
5. Router computes new path (straight/elbow/curved)
   │   Uses anchor positions on A and B
   │   Respects other items (obstacle avoidance P2)
   │
6. ConnectorService.updateConnector(C, { path, waypoints })
   │
7. React Flow re-renders Edge C only (per-ID subscription)
   │
8. AutosaveWriter.enqueue({ upsertConnector: C })
```