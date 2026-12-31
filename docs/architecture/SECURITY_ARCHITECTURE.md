# Security Architecture — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Threat Model

| Asset | Threat | Mitigation |
|---|---|---|
| User boards (IP, notes) | Local malware reads files | OS file permissions; no encryption at rest (offline, user owns machine) |
| Executable code | Supply chain attack | Pinned deps, `npm audit`, vendor critical deps |
| Imported files (.lboard, PDF, images) | Malformed → RCE | Validation in Main, sandboxed PDF.js, no script execution |
| IPC messages | Prototype pollution, injection | Zod validation, allowlist, frozen schemas |
| Memory | Secrets in heap | No secrets (offline, no keys) |

**Trust Boundary**: Main Process (Trusted) ↔ Renderer (Untrusted)

---

## Electron Hardening

### BrowserWindow Configuration

```typescript
const win = new BrowserWindow({
  webPreferences: {
    preload: path.join(__dirname, 'preload.js'),
    contextIsolation: true,           // Enforced
    nodeIntegration: false,           // Enforced
    sandbox: true,                    // Enforced
    webSecurity: true,                // Enforced
    allowRunningInsecureContent: false,
    experimentalFeatures: false,
    nativeWindowOpen: false,
    webviewTag: false,
    spellcheck: false,                // No network
    enableRemoteModule: false,        // Removed in Electron 14+
  },
});

// Disable dev tools in production
if (!isDev) {
  win.webContents.on('devtools-opened', () => {
    win.webContents.closeDevTools();
  });
  app.commandLine.appendSwitch('disable-dev-tools');
}
```

### Content Security Policy

```html
<meta http-equiv="Content-Security-Policy" content="
  default-src 'self';
  script-src 'self' 'wasm-unsafe-eval';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: blob:;
  font-src 'self' data:;
  connect-src 'none';
  frame-src 'none';
  object-src 'none';
  base-uri 'none';
  form-action 'none';
  worker-src 'self' blob:;
  manifest-src 'self';
">
```

**Notes**:
- `'wasm-unsafe-eval'` required for `harfbuzzjs` WASM compilation
- `'unsafe-inline'` for styled-components dynamic themes
- `connect-src 'none'` enforces zero network

---

## IPC Security

### Channel Allowlist (23 Channels)

```typescript
// Preload: exposed API
const ALLOWED_CHANNELS = [
  'board:create', 'board:get', 'board:list', 'board:update', 'board:delete',
  'board:export', 'board:import',
  'item:create', 'item:update', 'item:delete', 'item:batch',
  'connector:create', 'connector:update', 'connector:delete',
  'record:create', 'record:update', 'record:delete', 'record:batch',
  'asset:ingest', 'asset:get', 'asset:delete',
  'snapshot:create', 'snapshot:list', 'snapshot:restore',
  'search:query', 'search:index',
  'settings:get', 'settings:set',
  'autosave:batch',
  'dialog:showOpen', 'dialog:showSave', 'dialog:showMessage',
] as const;
```

### Validation Pattern (Main Process)

```typescript
ipcMain.handle('item:update', async (event, payload) => {
  // 1. Validate schema
  const result = ItemUpdateSchema.safeParse(payload);
  if (!result.success) {
    logger.warn('IPC validation failed', { channel: 'item:update', error: result.error });
    throw new Error('Invalid payload');
  }
  
  // 2. Authorization (board exists, not trashed)
  const board = await boardService.getBoard(result.data.boardId);
  if (!board || board.trashedAt) throw new Error('Board not accessible');
  
  // 3. Execute
  return await itemService.updateItem(result.data.id, result.data.changes);
});
```

### Input Sanitization

- All strings: max length enforced in Zod
- Paths: validated against allowed roots (Documents, Desktop, backup folder)
- JSON: parsed with `JSON.parse` (no `eval`)
- File uploads: MIME type allowlist, size limit (100MB), streaming hash

---

## File System Security

### Allowed Roots

```typescript
const ALLOWED_ROOTS = [
  path.join(os.homedir(), 'Documents', 'OnePillar'),
  path.join(os.homedir(), 'Desktop'),
  // User-configured backup folder (validated on set)
];
```

### Path Validation

```typescript
function validatePath(userPath: string): string {
  const resolved = path.resolve(userPath);
  
  // Must be under allowed root
  const allowed = ALLOWED_ROOTS.some(root => 
    resolved.startsWith(path.resolve(root) + path.sep) || 
    resolved === path.resolve(root)
  );
  if (!allowed) throw new Error('Path not allowed');
  
  // No traversal
  if (resolved.includes('..')) throw new Error('Invalid path');
  
  return resolved;
}
```

### Import Validation

| Format | Validation |
|---|---|
| `.lboard` | Schema version, checksums, Zod schema, asset hash verification |
| PDF | PDF.js in sandboxed renderer; no JS execution; size limit |
| Images | `sharp` metadata check; MIME allowlist (PNG, JPEG, SVG, WebP); dimensions limit |
| CSV | Streaming parse; row limit; encoding detection |

---

## Dependency Security

### Pinned Versions

```json
{
  "electron": "30.0.0",
  "react": "18.3.0",
  "@xyflow/react": "12.1.0",
  "perfect-freehand": "1.2.0",
  "pdfjs-dist": "4.5.0",
  "better-sqlite3": "9.4.0",
  "zod": "3.23.0",
  "pdf-lib": "1.17.0",
  "elkjs": "0.9.0",
  "mermaid": "10.9.0"
}
```

### Audit Process

1. `npm audit` on every `npm install`
2. `electron-audit` for Electron-specific CVEs
3. Dependabot PRs auto-merged for patch versions only
4. Quarterly manual review of transitive dependencies
5. Vendor critical deps if abandoned (`vendor/` folder)

---

## Runtime Protections

| Protection | Implementation |
|---|---|
| ASLR/DEP | Electron inherits from Chromium |
| Heap corruption | `better-sqlite3` uses SQLite C API (bounds checked) |
| WASM sandbox | `harfbuzzjs` in dedicated Web Worker, no shared memory |
| PDF.js isolation | Runs in sandboxed renderer; no file access |
| Prototype pollution | `Object.freeze` on all IPC schemas; Zod strips unknown keys |

---

## Security Testing (M0 Gate)

| Test | Tool | Pass Criteria |
|---|---|---|
| Context isolation | `console.log(contextIsolation)` | `true` |
| Node integration disabled | `require('fs')` in renderer | ReferenceError |
| Sandbox enabled | `process.sandboxed` | `true` |
| IPC allowlist | Invoke unlisted channel | Error |
| Input validation | Malformed payload | Rejected |
| CSP | Inject `<script>` | Blocked |
| `openExternal` | Click `http://` link | No navigation |
| File dialog filters | Select `.exe` | Not shown |
| Path traversal | Import `../../../etc/passwd` | Rejected |
| Network isolation | Wireshark during offline test | 0 outbound |
| Dependency audit | `npm audit` + `electron-audit` | 0 critical/high |

---

## Incident Response

| Scenario | Response |
|---|---|
| CVE in Electron | Update to patched version within 48h; rebuild installer |
| CVE in dependency | Update if patch; vendor if abandoned; assess exploitability |
| Malicious import reported | Add validation rule; release patch |
| Data exfiltration attempt | Impossible (no network); log and investigate |

---

## Compliance

| Standard | Status |
|---|---|
| SOC 2 Type II | N/A (local app, no service) |
| GDPR | Compliant by design (no personal data collection, local only) |
| WCAG 2.2 AA | Target (see ADR-0010) |
| ISO 27001 | N/A |

---

## Related Documents

- ADR-0009: Security Architecture
- RESEARCH_ELECTRON_SECURITY.md
- DATA_ARCHITECTURE.md (import validation)