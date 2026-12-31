# C4 Level 1: System Context — OnePillar

Version: 1.0
Date: 2026-12-31

---

## System Context Diagram

```mermaid
C4Context
title System Context Diagram - OnePillar

Person(user, "User", "Single user on Windows 10/11 PC with mouse/keyboard, optional pen tablet")

System(onepillar, "OnePillar", "Offline visual whiteboard: infinite canvas, diagrams, planning, documents, presentations. All data local.")

System_Ext(os, "Windows OS", "File system, registry, native dialogs, WebView2 runtime")
System_Ext(filesystem, "Local File System", "Board files (.lboard), assets, backups, settings")
System_Ext(assets, "Asset Storage", "Content-addressed asset store (images, PDFs, fonts)")
System_Ext(db, "SQLite Database", "Boards, items, connectors, records, snapshots, search index")

Rel(user, onepillar, "Creates, edits, exports, presents boards")
Rel(onepillar, os, "File dialogs, window management, native menus")
Rel(onepillar, filesystem, "Read/write .lboard, backup, import/export")
Rel(onepillar, assets, "Store/retrieve content-addressed assets")
Rel(onepillar, db, "CRUD + search (FTS5)")

UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="1")
```

---

## Elements

| Element | Type | Description |
|---|---|---|
| **User** | Person | Single human operator. Content in Arabic and English. No collaboration. |
| **OnePillar** | Software System | The application. Electron + React + TypeScript. Fully offline. |
| **Windows OS** | External System | Host OS. Provides file system, native dialogs, WebView2, pen/pointer events. |
| **Local File System** | External System | Persistent storage for `.lboard` files, backups, user settings. |
| **Asset Storage** | External System | Content-addressed blob store (SHA-256) for images, PDFs, fonts. Deduplicated. |
| **SQLite Database** | External System | Embedded relational DB. WAL mode. Stores all structured data + FTS5 index. |

---

## Boundaries

```
┌─────────────────────────────────────────────────────────────────┐
│                      USER'S PC (Trust Boundary)                 │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐          │
│  │  OnePillar   │  │   SQLite     │  │ Asset Store  │          │
│  │  (App)       │  │   (DB)       │  │  (Files)     │          │
│  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘          │
│         │                 │                 │                   │
│         └─────────────────┼─────────────────┘                   │
│                           ▼                                     │
│              ┌────────────────────────┐                          │
│              │   Local File System    │                          │
│              │   (OS Managed)         │                          │
│              └────────────────────────┘                          │
└─────────────────────────────────────────────────────────────────┘
```

**No external network boundaries** — OnePillar makes zero outbound connections.

---

## Data Flows

| Flow | Direction | Protocol | Frequency |
|---|---|---|---|
| User input | User → OnePillar | Keyboard, mouse, pen, touch | Continuous |
| Board persistence | OnePillar → SQLite | SQL (WAL) | ≤2s (autosave) |
| Asset storage | OnePillar → Asset Store | File I/O (SHA-256) | On import/paste |
| File export | OnePillar → File System | `.lboard` (ZIP) | User-initiated |
| File import | File System → OnePillar | `.lboard` (ZIP) | User-initiated |
| Backup | OnePillar → File System | Incremental copy | Scheduled (daily/weekly) |
| Settings | OnePillar ↔ File System | JSON | On change |

---

## Non-Functional Constraints

| Constraint | Detail |
|---|---|
| **Offline** | Zero network calls. No telemetry, updates, fonts, or sync. |
| **Privacy** | All data never leaves the PC. |
| **Crash Safety** | ≤2s data loss (WAL + snapshots). |
| **Portability** | `.lboard` imports on clean install. |
| **Performance** | 60fps@1k, 30fps@5k, <2s load, <1GB RAM. |
| **Accessibility** | WCAG 2.2 AA, full keyboard, Arabic RTL. |
| **Platform** | Windows 10 1903+ / Windows 11. x64. |

---

## Future Optional Integrations (Out of Scope v1.x)

| Integration | Status | Notes |
|---|---|---|
| Local AI (Ollama) | R6 | Optional, fully disabled by default |
| Cloud sync | Never | Explicitly excluded |
| Collaboration | Never | Explicitly excluded |
| Mobile/Web | Never | Explicitly excluded |