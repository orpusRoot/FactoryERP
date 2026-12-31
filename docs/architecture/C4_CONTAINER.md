# C4 Level 2: Container Diagram — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Container Diagram

```mermaid
C4Container
title Container Diagram - OnePillar

Person(user, "User")

System_Boundary(app, "OnePillar Application") {
    Container(main, "Main Process", "Electron (Node.js)", "Owns DB, file system, native APIs; single writer; IPC host")
    Container(renderer, "Renderer Process", "React + TypeScript + Vite", "UI, canvas, editing; sandboxed, no Node; context isolated")
    Container(preload, "Preload Script", "TypeScript", "Typed IPC bridge (contextBridge); allowlisted channels; Zod validation")
    ContainerDb(db, "SQLite Database", "SQLite 3 (WAL, synchronous=FULL)", "Boards, items, connectors, records, snapshots, FTS5 index")
    Container(files, "Asset Storage", "Local Files (Content-Addressed)", "Images, PDFs, fonts; SHA-256 deduplication")
    Container(backup, "Backup Service", "Node.js (node-cron)", "Scheduled incremental backup to user folder")
}

System_Ext(os, "Windows OS", "File dialogs, WebView2, Pointer Events, Native Menus")

Rel(user, renderer, "Interacts via UI")
Rel(renderer, preload, "Typed IPC (contextBridge)")
Rel(preload, main, "ipcRenderer.invoke / ipcMain.handle")
Rel(main, db, "SQL (better-sqlite3)")
Rel(main, files, "File I/O (fs/promises)")
Rel(main, os, "Native APIs (dialog, shell, clipboard)")
Rel(backup, db, "Reads for backup")
Rel(backup, files, "Copies assets")
Rel(backup, os, "Scheduled trigger")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

---

## Containers

| Container | Technology | Responsibility | Trust Level |
|---|---|---|---|
| **Main Process** | Electron 30+ (Node.js) | Database, file system, native dialogs, IPC handlers, autosave writer, backup scheduler | **Trusted** (full Node + OS access) |
| **Renderer Process** | React 18 + TypeScript + Vite | All UI, canvas (React Flow), editing, export rendering | **Untrusted** (sandboxed, no Node, context isolated) |
| **Preload Script** | TypeScript (compiled) | Typed IPC bridge (`contextBridge`), channel allowlist, input validation proxy | **Privileged** (bridge only) |
| **SQLite Database** | SQLite 3 (better-sqlite3) | Persistent storage: boards, items, connectors, records, snapshots, FTS5 | **Trusted** (Main process only) |
| **Asset Storage** | Local Files (SHA-256 sharded) | Content-addressed blobs: images, PDFs, fonts | **Trusted** (Main process only) |
| **Backup Service** | Node.js (node-cron) | Scheduled incremental backup to user folder | **Trusted** (Main process) |

---

## Communication Protocols

### Renderer ↔ Main (IPC)

| Channel Pattern | Direction | Validation |
|---|---|---|
| `board:*` | Renderer → Main | Zod schema per channel |
| `item:*` | Renderer → Main | Zod schema |
| `connector:*` | Renderer → Main | Zod schema |
| `record:*` | Renderer → Main | Zod schema |
| `asset:*` | Renderer → Main | Zod schema |
| `snapshot:*` | Renderer → Main | Zod schema |
| `search:*` | Renderer → Main | Zod schema |
| `settings:*` | Bidirectional | Zod schema |
| `autosave:batch` | Renderer → Main | Zod schema |
| `dialog:*` | Renderer → Main | Main-only implementation |
| `*`:events | Main → Renderer | One-way, typed payloads |

**Security**: All channels in allowlist (23 channels). Unknown channels throw.

### Main ↔ SQLite

- `better-sqlite3` synchronous API
- WAL mode, `synchronous=FULL`
- Single writer (Main process)
- Transactions per autosave batch

### Main ↔ Asset Storage

- `fs/promises` async API
- SHA-256 streaming hash on ingest
- Sharded directory: `assets/{hash[0:2]}/{hash}`
- Ref-count for deduplication/GC

---

## Trust Boundaries

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         MAIN PROCESS (Trusted)                              │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   SQLite    │  │ Asset Store │  │  Backup Svc │  │  Native API │        │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘        │
│         │                │                │                │                │
└─────────┼────────────────┼────────────────┼────────────────┼────────────────┘
          │                │                │                │
          ▼                ▼                ▼                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      PRELOAD (Privileged Bridge)                            │
│  - contextBridge.exposeInMainWorld('onePillar', typedApi)                  │
│  - Channel allowlist (23 channels)                                         │
│  - Input validation proxy                                                  │
└────────────────────────────────────┬────────────────────────────────────────┘
                                     │ IPC (contextBridge)
                                     ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                      RENDERER PROCESS (Untrusted)                           │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐        │
│  │   React UI  │  │  Canvas     │  │  Export     │  │  Workers    │        │
│  │  (Components)│  │ (React Flow)│  │ (PNG/SVG/PDF)│  │ (Shaping)   │        │
│  └─────────────┘  └─────────────┘  └─────────────┘  └─────────────┘        │
│  - nodeIntegration: false                                                  │
│  - contextIsolation: true                                                  │
│  - sandbox: true                                                           │
│  - CSP enforced                                                            │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Data Flow: Autosave (Critical Path)

```
1. User edits (Renderer)
   │
2. Debounce 500ms → batch operations
   │
3. IPC: autosave:batch { boardId, operations[] }
   │  (validated in Preload → Main)
   ▼
4. Main: Writer Queue (serialized)
   │
5. SQLite: BEGIN IMMEDIATE
   │  Execute operations
   │  COMMIT (fsync via synchronous=FULL)
   ▼
6. WAL frame written → durable
   │
7. Response: { committedAt, version }
   │
8. Renderer: Updates "Saved" indicator
```

---

## Technology Choices per Container

| Container | Key Libraries |
|---|---|
| Main | `electron`, `better-sqlite3`, `node-cron`, `zod`, `fs/promises`, `crypto` |
| Renderer | `react`, `react-dom`, `@xyflow/react`, `perfect-freehand`, `@tiptap/core`, `pdfjs-dist`, `bidi-shaper`, `harfbuzzjs`, `pdf-lib`, `elkjs`, `mermaid` |
| Preload | `electron` (contextBridge, ipcRenderer), `zod` (schemas) |
| Backup | `node-cron`, `better-sqlite3` (backup API), `fs/promises` |

---

## Deployment Notes

- All containers run in **single Electron process** (Main + Renderer + Preload)
- Backup Service runs as `setInterval` in Main (or `node-cron` job)
- Web Workers (shaping, export) spawned from Renderer
- No separate processes, no microservices