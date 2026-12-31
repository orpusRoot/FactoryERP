# Deployment Architecture — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Overview

Windows desktop application packaged as NSIS installer via `electron-builder`. Single executable, no dependencies, offline-first.

---

## Build Pipeline

```
Source (TypeScript)
       │
       ▼
┌──────────────────┐
│ Vite Build       │  → dist/renderer (React app)
│ (ESBuild/Rollup) │
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ tsc (Main)       │  → dist/main (Main process + Preload)
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ electron-builder │  → OnePillar Setup x.x.x.exe
│ (NSIS)           │     + Portable .exe
└──────────────────┘
```

### Build Commands

```json
{
  "scripts": {
    "build:renderer": "vite build --mode production",
    "build:main": "tsc -p tsconfig.main.json",
    "build:preload": "tsc -p tsconfig.preload.json",
    "build": "npm run build:main && npm run build:preload && npm run build:renderer",
    "package": "npm run build && electron-builder --win --x64",
    "package:portable": "npm run build && electron-builder --win portable --x64"
  }
}
```

---

## electron-builder Configuration

```json
{
  "build": {
    "appId": "com.onepillar.app",
    "productName": "OnePillar",
    "copyright": "Copyright © 2026 OnePillar",
    "directories": {
      "output": "dist/installer",
      "buildResources": "build"
    },
    "files": [
      "dist/**/*",
      "package.json",
      "fonts/**/*",
      "assets/**/*"
    ],
    "extraResources": [
      { "from": "fonts", "to": "fonts", "filter": ["**/*"] }
    ],
    "win": {
      "target": [
        { "target": "nsis", "arch": ["x64"] },
        { "target": "portable", "arch": ["x64"] }
      ],
      "icon": "build/icon.ico",
      "requestedExecutionLevel": "user",
      "verifyUpdateCodeSignature": false
    },
    "nsis": {
      "oneClick": false,
      "allowToChangeInstallationDirectory": true,
      "createDesktopShortcut": true,
      "createStartMenuShortcut": true,
      "shortcutName": "OnePillar",
      "uninstallDisplayName": "OnePillar",
      "license": "build/LICENSE.txt",
      "includeUnicode": true,
      "installerIcon": "build/installer-icon.ico",
      "uninstallerIcon": "build/uninstaller-icon.ico",
      "headerImage": "build/header.bmp",
      "welcomeImage": "build/welcome.bmp",
      "perMachine": false,
      "runAfterFinish": true
    },
    "portable": {
      "artifactName": "OnePillar-${version}-portable.exe"
    },
    "publish": null
  }
}
```

---

## Installer Behavior

### NSIS Installer

1. **Welcome** → License → Destination → Components → Install → Finish
2. **Default install**: `%LOCALAPPDATA%\Programs\OnePillar`
3. **Shortcuts**: Start Menu + Desktop
4. **File association**: `.lboard` → OnePillar
5. **Auto-launch**: Optional on finish
6. **Uninstaller**: Created in install dir

### Portable

- Single `.exe` — no install, runs from any folder
- Data stored in `./OnePillar-data` next to exe
- No shortcuts, no file association

---

## Code Signing

### Certificate

- **Type**: EV Code Signing Certificate (required for SmartScreen)
- **Provider**: DigiCert / Sectigo / GlobalSign
- **Storage**: Azure Key Vault / AWS Signer / HSM

### Signing Process

```bash
# electron-builder with CSC (Windows)
CSC_LINK="https://vault.azure.net/..." \
CSC_KEY_PASSWORD="****" \
electron-builder --win --x64
```

### Verification

```powershell
# Verify signature
Get-AuthenticodeSignature "OnePillar Setup 1.0.0.exe" | Format-List
```

---

## Distribution

| Channel | Method |
|---|---|
| **Website** | Direct download (HTTPS) |
| **GitHub Releases** | Assets attached to tags |
| **Winget** | `winget install OnePillar.OnePillar` (community repo) |
| **Manual** | Portable exe for air-gapped machines |

---

## Installation Directories

| Type | Path |
|---|---|
| **App (installed)** | `%LOCALAPPDATA%\Programs\OnePillar\` |
| **App Data (installed)** | `%APPDATA%\OnePillar\` |
| **App Data (portable)** | `<exe-dir>\OnePillar-data\` |
| **User Documents** | `%USERPROFILE%\Documents\OnePillar\` (default backup) |

### App Data Structure

```
OnePillar/
├── onepillar.db              # SQLite database
├── onepillar.db-wal          # WAL file
├── onepillar.db-shm          # Shared memory
├── assets/                   # Content-addressed assets
│   ├── ab/
│   └── ...
├── backups/                  # Pre-migration, scheduled
│   ├── pre-migration-v1-*.db
│   └── scheduled-*.db
├── logs/                     # Crash logs, debug
│   └── crash-*.log
├── settings.json             # User preferences
└── temp/                     # Temporary exports, imports
```

---

## Update Strategy (Post-R1)

### Current (R1): Manual Only

- User downloads new installer from website/GitHub
- Run installer → upgrades in place
- Data preserved (separate AppData folder)

### Future (R2+): Opt-in Check

```typescript
// Settings: "Check for updates on startup" (default: false)
async function checkForUpdates(): Promise<void> {
  if (!settings.get('update.checkOnStartup')) return;
  
  try {
    const response = await fetch('https://api.github.com/repos/onepillar/onepillar/releases/latest', {
      signal: AbortSignal.timeout(5000)
    });
    const release = await response.json();
    if (compareVersions(release.tag_name, app.getVersion()) > 0) {
      showUpdateNotification(release.html_url);
    }
  } catch {
    // Silent fail — offline or error
  }
}
```

**No auto-download, no background updates** — user initiates.

---

## System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 1903 (18362) | Windows 11 22H2 |
| CPU | x64, 2 cores | x64, 4+ cores |
| RAM | 4 GB | 8+ GB |
| Disk | 2 GB free | 10+ GB free (SSD) |
| GPU | DirectX 11 | DirectX 12, dedicated VRAM |
| WebView2 | Evergreen Bootstrapper | Included in Windows 11 |

---

## First Run Experience

1. Installer completes → Launch OnePillar
2. Splash screen (1-2s) → Dashboard
3. Empty state: "Welcome to OnePillar" + "Create Board" button
4. Optional: Quick tour (3 steps) — Canvas, Tools, Planning
5. Settings accessible via gear icon

---

## Uninstall

- Removes: App folder, Start Menu, Desktop shortcut, File association
- **Preserves**: `%APPDATA%\OnePillar\` (user data, boards, settings)
- User can manually delete AppData if desired

---

## Testing Checklist (R1 Gate)

| Test | Environment | Pass Criteria |
|---|---|---|
| Clean install | Win10 1903 VM | Installs, launches, creates board |
| Clean install | Win11 22H2 VM | Installs, launches, creates board |
| Portable run | Win10/11 | Runs, creates board in portable data |
| Upgrade install | Win10 (v1.0→v1.1) | Data preserved, new version runs |
| Uninstall | Win10 | App removed, data preserved |
| File association | Win10 | Double-click `.lboard` opens app |
| Code signature | Win10/11 | Valid signature, no SmartScreen warning |
| Antivirus scan | Windows Defender | No false positives |

---

## Related Documents

- ADR-0001 (Canvas Engine — affects bundle size)
- DATA_ARCHITECTURE.md (data locations)
- RUNTIME_ARCHITECTURE.md (startup sequence)