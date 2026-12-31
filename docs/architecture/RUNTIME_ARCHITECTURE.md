# Runtime Architecture — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Application Startup Sequence

```
┌─────────────────────────────────────────────────────────────────────┐
│                         ELECTRON MAIN PROCESS                       │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Parse CLI args, check single instance lock                       │
│ 2. Initialize logging (file + console)                              │
│ 3. Load settings (app + user)                                       │
│ 4. Open SQLite DB (WAL, FULL, migrations)                           │
│    ├─ Run pending migrations (pre-migration backup)                 │
│    ├─ PRAGMA integrity_check                                        │
│    └─ Replay uncommitted autosave_log entries                       │
│ 5. Initialize services: Board, Item, Connector, Record, Asset,      │
│    Snapshot, Search, Settings, AutosaveWriter, ImportExport, Backup │
│ 6. Register IPC handlers (23 channels)                              │
│ 7. Start BackupService (if scheduled)                               │
│ 8. Create BrowserWindow (Renderer)                                  │
│    ├─ webPreferences: preload, sandbox, contextIsolation, CSP      │
│    ├─ Load renderer URL (file:// or dev server)                     │
│    └─ Window ready → show                                           │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      ELECTRON RENDERER PROCESS                      │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│ 1. Vite/React app bootstrap                                         │
│ 2. Providers: Theme, I18n, Commands, IPC Client, AppStore          │
│ 3. Restore window state (bounds, maximized)                         │
│ 4. Load dashboard: list boards (IPC: board:list)                    │
│ 5. Ready for interaction                                            │
└─────────────────────────────────────────────────────────────────────┘
```

---

## Process Lifecycle

### Main Process

| Event | Handler |
|---|---|
| `app.whenReady()` | Startup sequence above |
| `window-all-closed` | Quit (except macOS) |
| `activate` | Re-create window if none |
| `before-quit` | Flush autosave, checkpoint WAL, stop backup |
| `uncaughtException` | Log, attempt graceful shutdown |
| `SIGINT/SIGTERM` | Same as before-quit |

### Renderer Process

| Event | Handler |
|---|---|
| `DOMContentLoaded` | React bootstrap |
| `beforeunload` | Confirm if unsaved changes (autosave handles) |
| `visibilitychange` | Pause/resume workers, throttle animations |
| `focus` | Sync clipboard, check for external changes |

---

## IPC Communication Patterns

### Request-Response (Invoke)

```
Renderer                          Main
   │                                │
   ├─ invoke('board:get', id) ─────►│
   │                                ├─ Validate (Zod)
   │                                ├─ Execute (BoardService)
   │                                │
   │◄───────────────────────────────┤ Resolve Promise
   │                                │
```

### Event Streaming (On/Once)

```
Main                              Renderer
   │                                │
   ├─ webContents.send('board:changed', data) ──►│
   │                                ├─ Listener callback
   │                                │
```

### Channels by Pattern

| Pattern | Channels |
|---|---|
| Request-Response | All `board:*`, `item:*`, `connector:*`, `record:*`, `asset:*`, `snapshot:*`, `search:*`, `settings:*`, `autosave:*`, `dialog:*` |
| Events (Main→Renderer) | `board:changed`, `item:changed`, `connector:changed`, `record:changed`, `autosave:status`, `backup:progress` |

---

## Autosave Runtime

### Data Flow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│  Renderer   │────►│   Preload   │────►│    Main     │────►│   SQLite    │
│  (Edits)    │     │  (Validate) │     │  (Writer)   │     │   (WAL)     │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
      │                   │                   │                   │
      │ 1. Edit occurs    │                   │                   │
      │ 2. Debounce 500ms │                   │                   │
      │ 3. Batch ops      │                   │                   │
      │ 4. IPC invoke     │────► 5. Validate  │                   │
      │                   │                   ├─ 6. Queue batch   │
      │                   │                   ├─ 7. Transaction   │
      │                   │                   │    BEGIN IMMEDIATE│
      │                   │                   │    Execute ops    │
      │                   │                   │    COMMIT         │
      │                   │                   │                   │
      │◄──────────────────┤ 8. Response       │◄──────────────────┤
      │    {version, ts}  │    (committed)    │    (durable)      │
      │                   │                   │                   │
      │ 9. Update UI      │                   │ 10. Checkpoint    │
      │    "Saved"        │                   │     (background)  │
```

### Writer Queue (Main Process)

```typescript
class AutosaveWriter {
  private queues = new Map<UUID, AutosaveOperation[]>();
  private timers = new Map<UUID, NodeJS.Timeout>();
  private processing = new Set<UUID>();
  
  enqueue(boardId: UUID, ops: AutosaveOperation[]): void {
    const existing = this.queues.get(boardId) || [];
    this.queues.set(boardId, [...existing, ...ops]);
    
    // Reset debounce timer
    const timer = this.timers.get(boardId);
    if (timer) clearTimeout(timer);
    
    this.timers.set(boardId, setTimeout(() => this.flush(boardId), 500));
  }
  
  async flush(boardId: UUID): Promise<void> {
    if (this.processing.has(boardId)) return;
    this.processing.add(boardId);
    
    const ops = this.queues.get(boardId) || [];
    this.queues.delete(boardId);
    this.timers.delete(boardId);
    
    if (ops.length === 0) {
      this.processing.delete(boardId);
      return;
    }
    
    try {
      await this.executeBatch(boardId, ops);
      // Mark autosave_log entries committed
    } catch (e) {
      // Re-queue for retry
      this.enqueue(boardId, ops);
    } finally {
      this.processing.delete(boardId);
    }
  }
}
```

---

## Event Handling

### Board-Level Events

| Event | Source | Consumers |
|---|---|---|
| `board:created` | Main (BoardService) | Dashboard (refresh list) |
| `board:updated` | Main (BoardService) | BoardView (title, thumbnail) |
| `board:trashed` | Main (BoardService) | Dashboard (move to trash) |
| `board:restored` | Main (BoardService) | Dashboard (restore) |

### Item-Level Events

| Event | Source | Consumers |
|---|---|---|
| `item:created` | Main (ItemService) | CanvasViewport (mount node) |
| `item:updated` | Main (ItemService) | CanvasViewport (update node), SelectionManager |
| `item:moved` | Main (ItemService) | ConnectorService (recalculate), CanvasViewport |
| `item:deleted` | Main (ItemService) | CanvasViewport (unmount), ConnectorService (cascade) |

### Connector Events

| Event | Source | Consumers |
|---|---|---|
| `connector:created` | Main (ConnectorService) | CanvasViewport (mount edge) |
| `connector:updated` | Main (ConnectorService) | CanvasViewport (update edge) |
| `connector:recalculated` | Renderer (ConnectorService) | CanvasViewport (reroute) |

### Planning Events

| Event | Source | Consumers |
|---|---|---|
| `record:created` | Main (RecordService) | KanbanView, TableView, TimelineView |
| `record:updated` | Main (RecordService) | All planning views (reactive) |
| `record:deleted` | Main (RecordService) | All planning views |

---

## Recovery Procedures

### Startup Recovery

```typescript
async function recoverOnStartup(): Promise<void> {
  // 1. Check DB integrity
  const integrity = db.pragma('integrity_check');
  if (integrity !== 'ok') {
    // 2. Restore from latest snapshot
    const latestSnapshot = await snapshotService.getLatest(boardId);
    if (latestSnapshot) {
      await restoreFromSnapshot(latestSnapshot);
    }
    // 3. Replay autosave_log since snapshot
    await replayAutosaveLog(boardId, latestSnapshot.createdAt);
  }
  
  // 4. Checkpoint WAL
  db.pragma('wal_checkpoint(TRUNCATE)');
  
  // 5. Prune old autosave_log
  db.exec('DELETE FROM autosave_log WHERE committed = 1 AND server_ts < ?', 
    Date.now() - 24*60*60*1000);
}
```

### Crash During Edit

1. Process killed → WAL has uncommitted frames
2. Restart → SQLite auto-replays WAL on open
3. `autosave_log` has uncommitted entries
4. Replay uncommitted log entries in order
5. Board state consistent at last committed transaction

---

## Background Workers (Renderer)

| Worker | Purpose | Communication |
|---|---|---|
| **ShapeWorker** | BiDi + HarfBuzz shaping | `postMessage` / `onmessage` |
| **ExportWorker** | PNG/SVG/PDF generation | `postMessage` / `onmessage` |
| **SearchWorker** | FTS5 query parsing | `postMessage` / `onmessage` |

### ShapeWorker Protocol

```typescript
// Renderer → Worker
{ type: 'shape', payload: { text, direction, font, size, cacheKey } }

// Worker → Renderer
{ type: 'shaped', payload: { runs: ShapedRun[], cacheKey } }
{ type: 'error', payload: { message, cacheKey } }
```

---

## Memory Management

### Main Process

- SQLite cache: 32MB (`PRAGMA cache_size = -32768`)
- Asset metadata: in-memory Map (lazy load)
- Autosave queues: bounded by debounce (max ~1000 ops)

### Renderer Process

- React Flow virtualization: only visible nodes mounted
- Node component pooling: reuse by type
- Shaped text cache: LRU 1000 entries
- Undo stack: 200 commands max (delta compressed)
- Export workers: terminated after use

---

## Shutdown Sequence

```
1. User closes window / Cmd+Q
   │
2. Renderer: beforeunload
   ├─ Flush pending autosave (IPC invoke, await)
   ├─ Save window state (bounds, zoom)
   └─ Terminate workers
   │
3. Main: before-quit
   ├─ AutosaveWriter.flushAll() (await)
   ├─ SQLite: checkpoint WAL (TRUNCATE)
   ├─ BackupService.stop()
   ├─ Close DB connection
   └─ Exit process
```