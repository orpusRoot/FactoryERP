# Research: Electron Security — OnePillar

Date: 2026-12-31
Status: Complete

---

## Executive Summary

**Security posture**: Maximum isolation for offline-first desktop app. No remote content, no Node in renderer, strict IPC allowlist, CSP, context isolation, sandbox enabled. All file access via Main process with path validation.

**Key principle**: Renderer is untrusted. Main process is trusted. Bridge is minimal, typed, validated.

---

## Electron Security Checklist (from electronjs.org/docs/latest/tutorial/security)

| # | Requirement | OnePillar Implementation |
|---|---|---|
| 1 | Only load secure content | `file://` protocol only; no `http/https` in renderer |
| 2 | Disable Node.js integration | `nodeIntegration: false` (default) |
| 3 | Enable context isolation | `contextIsolation: true` (default since Electron 12) |
| 4 | Enable sandbox | `sandbox: true` on all BrowserWindows |
| 5 | Use `contextBridge` for IPC | Typed `contextBridge.exposeInMainWorld('api', ...)` |
| 6 | Validate all IPC inputs | Zod schemas on Main process |
| 7 | Allowlist `shell.openExternal` | Block all (offline app); only `file://` for exports |
| 8 | Disable remote module | Not used (removed in Electron 14+) |
| 9 | Use `webPreferences.preload` | Single preload script per window type |
| 10 | Verify `webSecurity` | Enabled (default) |
| 11 | Set CSP | Strict CSP via `webPreferences.webSecurity` + meta tag |
| 12 | Use `nativeWindowOpen` | Disabled; no `window.open` |
| 13 | Disable `webview` tag | Not used |
| 14 | Keep Electron updated | Pin to latest stable; monitor CVEs |

---

## Process Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        MAIN PROCESS (Trusted)                   │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ SQLite DB   │  │ File System │  │ Native APIs │             │
│  │ (WAL, FULL) │  │ (Assets)    │  │ (dialog,    │             │
│  └──────┬──────┘  └──────┬──────┘  │  shell)     │             │
│         │               │          └──────┬──────┘             │
│         └───────────────┼─────────────────┘                    │
│                         ▼                                     │
│              ┌─────────────────────┐                          │
│              │ IPC Handlers        │                          │
│              │ (Validated, Typed)  │                          │
│              └──────────┬──────────┘                          │
└─────────────────────────┼─────────────────────────────────────┘
                          │ contextBridge (typed)
                          ▼
┌─────────────────────────────────────────────────────────────────┐
│                      RENDERER PROCESS (Untrusted)               │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │ React App   │  │ Preload API │  │ Canvas      │             │
│  │ (UI Logic)  │  │ (window.api)│  │ (xyflow)    │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│         │                                                       │
│         ▼                                                       │
│  ┌─────────────┐                                               │
│  │ NO Node.js  │  nodeIntegration: false                       │
│  │ NO require  │  contextIsolation: true                       │
│  └─────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘
```

---

## IPC Design: Typed Allowlist

### Preload Script (`preload/index.ts`)

```typescript
import { contextBridge, ipcRenderer } from 'electron';
import type { IpcChannels, IpcRequest, IpcResponse } from './ipc-schemas';

// Type-safe channel names
const ALLOWED_CHANNELS: readonly IpcChannels[] = [
  // Board operations
  'board:create', 'board:get', 'board:list', 'board:update', 'board:delete',
  'board:export', 'board:import',
  // Item operations
  'item:create', 'item:update', 'item:delete', 'item:batch',
  // Connector operations
  'connector:create', 'connector:update', 'connector:delete',
  // Record operations (planning)
  'record:create', 'record:update', 'record:delete', 'record:batch',
  // Asset operations
  'asset:ingest', 'asset:get', 'asset:delete',
  // Snapshot operations
  'snapshot:create', 'snapshot:list', 'snapshot:restore',
  // Search
  'search:query', 'search:index',
  // Settings
  'settings:get', 'settings:set',
  // Autosave
  'autosave:batch',
  // Dialogs (Main process only)
  'dialog:showOpen', 'dialog:showSave', 'dialog:showMessage',
] as const;

// Expose typed API
contextBridge.exposeInMainWorld('onePillar', {
  // Generic invoke with type narrowing
  invoke: <T extends IpcChannels>(
    channel: T,
    ...args: IpcRequest<T>['args']
  ): Promise<IpcResponse<T>> => {
    if (!ALLOWED_CHANNELS.includes(channel)) {
      throw new Error(`IPC channel not allowed: ${channel}`);
    }
    return ipcRenderer.invoke(channel, ...args);
  },
  
  // Event listeners (one-way, Main → Renderer)
  on: <T extends IpcChannels>(
    channel: T,
    listener: (event: Electron.IpcRendererEvent, ...args: IpcRequest<T>['args']) => void
  ): (() => void) => {
    if (!ALLOWED_CHANNELS.includes(channel)) {
      throw new Error(`IPC channel not allowed: ${channel}`);
    }
    ipcRenderer.on(channel, listener);
    return () => ipcRenderer.off(channel, listener);
  },
  
  // One-time listener
  once: <T extends IpcChannels>(
    channel: T,
    listener: (event: Electron.IpcRendererEvent, ...args: IpcRequest<T>['args']) => void
  ): void => {
    if (!ALLOWED_CHANNELS.includes(channel)) {
      throw new Error(`IPC channel not allowed: ${channel}`);
    }
    ipcRenderer.once(channel, listener);
  },
});

// Type declarations for renderer
declare global {
  interface Window {
    onePillar: typeof onePillarApi;
  }
}
```

### IPC Schemas (Zod Validation in Main)

```typescript
// packages/shared/src/ipc-schemas.ts
import { z } from 'zod';

export const BoardCreateSchema = z.object({
  title: z.string().min(1).max(255),
  folderId: z.string().uuid().nullable().optional(),
});

export const ItemUpdateSchema = z.object({
  id: z.string().uuid(),
  boardId: z.string().uuid(),
  changes: z.object({
    x: z.number().optional(),
    y: z.number().optional(),
    width: z.number().positive().optional(),
    height: z.number().positive().optional(),
    rotation: z.number().optional(),
    zIndex: z.number().optional(),
    parentId: z.string().uuid().nullable().optional(),
    style: z.record(z.unknown()).optional(),
    content: z.record(z.unknown()).optional(),
    isLocked: z.boolean().optional(),
    isVisible: z.boolean().optional(),
  }),
});

// Main process handler pattern
ipcMain.handle('item:update', async (event, payload) => {
  // 1. Validate input
  const result = ItemUpdateSchema.safeParse(payload);
  if (!result.success) {
    throw new Error(`Invalid payload: ${result.error.message}`);
  }
  
  // 2. Authorization: verify board ownership (single user, but validate board exists)
  const board = await boardService.getBoard(result.data.boardId);
  if (!board) throw new Error('Board not found');
  
  // 3. Execute
  return await itemService.updateItem(result.data.id, result.data.changes);
});
```

---

## Content Security Policy

```html
<!-- In renderer index.html -->
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  script-src 'self' 'wasm-unsafe-eval';  /* harfbuzzjs WASM */
  style-src 'self' 'unsafe-inline';      /* styled-components, dynamic themes */
  img-src 'self' data: blob:;            /* canvas toDataURL, PDF.js */
  font-src 'self' data:;                 /* bundled fonts */
  connect-src 'none';                    /* NO network */
  frame-src 'none';
  object-src 'none';
  base-uri 'none';
  form-action 'none';
  worker-src 'self' blob:;               /* Web Workers for shaping */
">
```

**Note**: `'wasm-unsafe-eval'` required for `harfbuzzjs` WASM compilation. No other unsafe-eval.

---

## File System Access: Controlled & Validated

### Allowed Operations (Main Process Only)

| Operation | Validation |
|---|---|
| `dialog.showOpenDialog` | Filter: `.lboard`, `.pdf`, `.png`, `.jpg`, `.svg`, `.csv`; `properties: ['openFile']` |
| `dialog.showSaveDialog` | Filter: same; default path: `~/Documents/OnePillar` |
| Asset ingest | SHA-256 hash; MIME type allowlist; size limit (100MB) |
| Board export | Write to user-selected path; atomic write (temp + rename) |
| Backup | User-configured folder; validate writable; incremental |

### Path Validation

```typescript
function validateUserPath(userPath: string, allowedRoots: string[]): string {
  const resolved = path.resolve(userPath);
  
  // Must be under allowed root (Documents, Desktop, user-selected backup)
  const allowed = allowedRoots.some(root => 
    resolved.startsWith(path.resolve(root) + path.sep) || resolved === path.resolve(root)
  );
  
  if (!allowed) {
    throw new Error('Path not allowed');
  }
  
  // No directory traversal
  if (resolved.includes('..')) {
    throw new Error('Invalid path');
  }
  
  return resolved;
}
```

---

## Import Validation (WS-5, DS-2)

### `.lboard` Import Pipeline

```typescript
async function importLBoard(filePath: string): Promise<Board> {
  // 1. Read file (streaming for large files)
  const stream = createReadStream(filePath);
  const parser = createJsonStreamParser();
  
  // 2. Validate schema version
  const header = await parser.readHeader();
  if (!SUPPORTED_VERSIONS.includes(header.version)) {
    throw new Error(`Unsupported .lboard version: ${header.version}`);
  }
  
  // 3. Validate checksums
  for await (const chunk of parser.chunks()) {
    if (chunk.type === 'asset') {
      const expectedHash = chunk.hash;
      const actualHash = await hashStream(chunk.data);
      if (expectedHash !== actualHash) {
        throw new Error('Asset checksum mismatch');
      }
    }
  }
  
  // 4. Deserialize with schema validation (Zod)
  const boardData = BoardImportSchema.parse(await parser.full());
  
  // 5. Ingest assets (deduplication)
  for (const asset of boardData.assets) {
    await assetService.ingestAsset(asset);
  }
  
  // 6. Create board with validated data
  return await boardService.createBoardFromImport(boardData);
}
```

### PDF Import (DS-2)

- PDF.js runs in **renderer** (sandboxed)
- Only `ArrayBuffer` passed to PDF.js via `URL.createObjectURL(blob)`
- No file system access from PDF.js
- Text layer extracted for search indexing (Main process)

---

## Security Testing Checklist (M0 Gate)

| Test | Tool/Method | Pass Criteria |
|---|---|---|
| Context isolation enabled | `console.log(contextIsolation)` in renderer | `true` |
| Node integration disabled | `require` in renderer | ReferenceError |
| Sandbox enabled | `process.sandboxed` in renderer | `true` |
| IPC allowlist enforced | Invoke unlisted channel | Error thrown |
| Input validation | Send malformed payload | Rejected, logged |
| CSP enforced | Inject `<script>alert(1)</script>` | Blocked |
| `openExternal` blocked | Click `http://` link | No navigation |
| File dialog filters | Try select `.exe` | Not shown |
| Path traversal | Import `../../../etc/passwd` | Rejected |
| No remote resources | Network monitor (Wireshark) | 0 outbound |
| Dependency audit | `npm audit` + `electron-audit` | 0 critical/high |

---

## Dependency Security

### Pinned Versions (package.json)

```json
{
  "dependencies": {
    "electron": "30.0.0",
    "react": "18.3.0",
    "react-dom": "18.3.0",
    "@xyflow/react": "12.1.0",
    "perfect-freehand": "1.2.0",
    "pdfjs-dist": "4.5.0",
    "better-sqlite3": "9.4.0",
    "zod": "3.23.0"
  }
}
```

### Audit Process

1. `npm audit` on every install
2. `electron-audit` for Electron-specific CVEs
3. Dependabot alerts monitored
4. Quarterly manual review of transitive deps
5. Vendor critical deps if abandoned (fork to `vendor/`)

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| Preload script compromised | Minimal surface; no eval; TypeScript strict; code review |
| IPC handler prototype pollution | Zod validation before any processing; frozen schemas |
| WASM memory corruption | `harfbuzzjs` sandboxed in Worker; no shared memory |
| PDF.js zero-day | Runs in sandboxed renderer; no file access; updated quarterly |
| Drag-drop file bypass | `webContents.setWindowOpenHandler` blocks; validate in Main |
| Developer tools in production | `app.commandLine.appendSwitch('disable-dev-tools')` |

---

## Decision

**Proceed with**: Maximum isolation configuration. All file/DB/native access in Main. Typed IPC allowlist with Zod validation. CSP + sandbox + context isolation. No network ever.

**ADR Reference**: ADR-0009 (Security Architecture)