# ADR-0009: Security Architecture

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires: "Renderer sandboxed, context isolation on, imported files validated, no script execution from imports" (NF-6). Offline-first, no network.

## Decision

**Maximum isolation: No Node in renderer, sandbox enabled, context isolation, typed IPC allowlist, CSP, all privileged operations in Main**.

### Configuration

```typescript
// Main process: BrowserWindow options
const win = new BrowserWindow({
  webPreferences: {
    preload: path.join(__dirname, 'preload.js'),
    contextIsolation: true,     // Enforced
    nodeIntegration: false,     // Enforced
    sandbox: true,              // Enforced
    webSecurity: true,          // Enforced
    allowRunningInsecureContent: false,
    experimentalFeatures: false,
    nativeWindowOpen: false,
    webviewTag: false,
  },
});
```

### IPC Allowlist (Preload)

- 23 channels total (see RESEARCH_ELECTRON_SECURITY.md)
- All validated with Zod schemas in Main
- No dynamic channel names

### CSP

```
default-src 'self';
script-src 'self' 'wasm-unsafe-eval';
style-src 'self' 'unsafe-inline';
img-src 'self' data: blob:;
font-src 'self' data:;
connect-src 'none';
worker-src 'self' blob:;
```

### File Access

- All via Main process dialogs
- Path validation against allowed roots
- MIME type allowlist for imports
- Size limits (100MB)

## Consequences

### Positive
- Zero remote attack surface
- No XSS → RCE path
- Import validation prevents malicious files
- Meets offline-first threat model

### Negative
- More boilerplate (IPC for everything)
- No direct `fs`/`path` in renderer (by design)
- WASM requires `'wasm-unsafe-eval'`

## Verification

M0 Security Gate:
- Electron security checklist: 14/14 pass
- `npm audit` + `electron-audit`: 0 critical/high
- Penetration test: IPC fuzzing, path traversal, CSP bypass

---

## Related Requirements

- NF-5 (Privacy - no network)
- NF-6 (Security)
- WS-5, DS-2 (Import Validation)