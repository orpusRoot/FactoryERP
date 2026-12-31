# Data Architecture — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Overview

Single SQLite database (`onepillar.db`) in WAL mode with content-addressed asset files. All structured data in DB; blobs in filesystem keyed by SHA-256.

---

## Database Schema

### Core Tables

```sql
-- Boards
CREATE TABLE boards (
    id TEXT PRIMARY KEY,                    -- UUID
    title TEXT NOT NULL,
    folder_id TEXT REFERENCES folders(id),
    tags TEXT NOT NULL DEFAULT '[]',        -- JSON array
    is_favorite INTEGER NOT NULL DEFAULT 0,
    thumbnail_hash TEXT REFERENCES assets(hash),
    created_at INTEGER NOT NULL,            -- Unix ms
    updated_at INTEGER NOT NULL,
    trashed_at INTEGER,                     -- NULL = active
    version INTEGER NOT NULL DEFAULT 1,
    kanban_config TEXT                      -- JSON
);

CREATE INDEX idx_boards_folder ON boards(folder_id);
CREATE INDEX idx_boards_trashed ON boards(trashed_at) WHERE trashed_at IS NOT NULL;
CREATE INDEX idx_boards_updated ON boards(updated_at DESC);

-- Folders
CREATE TABLE folders (
    id TEXT PRIMARY KEY,
    name TEXT NOT NULL,
    parent_id TEXT REFERENCES folders(id),
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL
);

CREATE INDEX idx_folders_parent ON folders(parent_id);

-- Items (Canvas Objects)
CREATE TABLE items (
    id TEXT PRIMARY KEY,
    board_id TEXT NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    type TEXT NOT NULL,                     -- ENUM: sticky, shape, text, frame, image, pdf, document, freehand, mindmap, connector-label
    x REAL NOT NULL,
    y REAL NOT NULL,
    width REAL NOT NULL CHECK (width > 0),
    height REAL NOT NULL CHECK (height > 0),
    rotation REAL NOT NULL DEFAULT 0,
    z_index INTEGER NOT NULL,
    parent_id TEXT REFERENCES items(id),
    style TEXT NOT NULL DEFAULT '{}',       -- JSON
    content TEXT NOT NULL DEFAULT '{}',     -- JSON (type-specific)
    is_locked INTEGER NOT NULL DEFAULT 0,
    is_visible INTEGER NOT NULL DEFAULT 1,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1
);

CREATE INDEX idx_items_board ON items(board_id);
CREATE INDEX idx_items_parent ON items(parent_id);
CREATE INDEX idx_items_zindex ON items(board_id, z_index);
CREATE INDEX idx_items_type ON items(board_id, type);

-- Connectors
CREATE TABLE connectors (
    id TEXT PRIMARY KEY,
    board_id TEXT NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    source_item_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
    source_anchor TEXT NOT NULL,            -- JSON
    target_item_id TEXT NOT NULL REFERENCES items(id) ON DELETE CASCADE,
    target_anchor TEXT NOT NULL,            -- JSON
    path_type TEXT NOT NULL,                -- straight, elbow, curved
    waypoints TEXT DEFAULT '[]',            -- JSON array
    style TEXT NOT NULL DEFAULT '{}',       -- JSON
    label TEXT,
    label_position REAL NOT NULL DEFAULT 0.5,
    z_index INTEGER NOT NULL,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    CHECK (source_item_id != target_item_id)
);

CREATE INDEX idx_connectors_board ON connectors(board_id);
CREATE INDEX idx_connectors_source ON connectors(source_item_id);
CREATE INDEX idx_connectors_target ON connectors(target_item_id);

-- Records (Planning)
CREATE TABLE records (
    id TEXT PRIMARY KEY,
    board_id TEXT NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    fields TEXT NOT NULL,                   -- JSON (see schema below)
    sort_order INTEGER NOT NULL DEFAULT 0,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1
);

CREATE INDEX idx_records_board ON records(board_id);
CREATE INDEX idx_records_sort ON records(board_id, sort_order);

-- Assets (Content-Addressed)
CREATE TABLE assets (
    hash TEXT PRIMARY KEY,                  -- SHA-256 hex
    mime_type TEXT NOT NULL,
    path TEXT NOT NULL,                     -- Relative to assets root
    size INTEGER NOT NULL CHECK (size > 0),
    ref_count INTEGER NOT NULL DEFAULT 1,
    created_at INTEGER NOT NULL
);

-- Snapshots (Version History)
CREATE TABLE snapshots (
    id TEXT PRIMARY KEY,
    board_id TEXT NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    name TEXT,                              -- NULL = auto
    data TEXT NOT NULL,                     -- JSON (full board state)
    data_hash TEXT NOT NULL,                -- SHA-256 of data
    size INTEGER NOT NULL,
    created_at INTEGER NOT NULL,
    is_auto INTEGER NOT NULL DEFAULT 1
);

CREATE INDEX idx_snapshots_board ON snapshots(board_id, created_at DESC);
CREATE INDEX idx_snapshots_hash ON snapshots(data_hash);

-- Settings
CREATE TABLE settings (
    key TEXT PRIMARY KEY,
    value TEXT NOT NULL,                    -- JSON
    scope TEXT NOT NULL CHECK (scope IN ('app', 'user'))
);

-- Autosave Log (Recovery)
CREATE TABLE autosave_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    board_id TEXT NOT NULL REFERENCES boards(id) ON DELETE CASCADE,
    operations TEXT NOT NULL,               -- JSON
    client_ts INTEGER NOT NULL,
    server_ts INTEGER NOT NULL,
    committed INTEGER NOT NULL DEFAULT 0
);

CREATE INDEX idx_autosave_log_board ON autosave_log(board_id, server_ts);
CREATE INDEX idx_autosave_log_uncommitted ON autosave_log(committed) WHERE committed = 0;

-- FTS5 Virtual Table (Search)
CREATE VIRTUAL TABLE search_index USING fts5(
    board_id UNINDEXED,
    item_id UNINDEXED,
    type UNINDEXED,
    content,
    tags,
    tokenize = 'custom_arabic'
);
```

---

## Record Fields JSON Schema

```json
{
  "title": "string (required, 1-255 chars)",
  "description": "TiptapJSON (rich text)",
  "status": "string (column ID from Kanban config)",
  "dueDate": "integer (Unix ms, nullable)",
  "tags": "string[]",
  "checklist": [
    { "id": "uuid", "text": "string", "done": "boolean" }
  ],
  "priority": "low|medium|high|critical",
  "assignee": "string",
  "estimate": "number",
  "startDate": "integer (Unix ms, nullable)",
  "dependencies": "string[] (record IDs)",
  "customFields": "{ key: value }"
}
```

---

## Asset Storage

### Directory Structure

```
assets/
├── ab/
│   └── abcd1234... (SHA-256 hash)
├── cd/
│   └── cdef5678...
└── ...
```

### Ingest Process

1. Compute SHA-256 stream hash
2. Check `assets` table for existing hash
3. If exists: increment `ref_count`, return existing
4. If new: write to `assets/{hash[0:2]}/{hash}`, insert row with `ref_count=1`

### Garbage Collection

- Run on backup or monthly
- `ref_count = 0` AND `created_at > 30 days` → delete file + row

---

## Search Index (FTS5)

### Tokenizer: Custom Arabic + English

```c
// SQLite extension: custom_arabic tokenizer
// Combines:
// - Unicode word boundaries
// - Arabic light stemming (ISRI)
// - English Porter2
// - Trigram fallback for partial
```

### Indexed Content

| Source | Fields Indexed |
|---|---|
| Sticky notes | `content.text` |
| Text blocks | `content.text` |
| Shapes | `content.text` (label) |
| Documents | `content.jsonContent` (extracted text) |
| Records | `fields.title`, `fields.description`, `fields.tags` |
| Frames | `content.title` |
| Connectors | `label` |

### Query Syntax

- `term` — prefix match (trigram)
- `"exact phrase"` — exact
- `term*` — wildcard
- `ar:مصطلح` — Arabic-specific (stemmed)

---

## Migration Strategy

### Version Tracking

```sql
PRAGMA user_version = 1;  -- Current schema version
```

### Migration Files

```
migrations/
├── 001_initial_schema.sql
├── 002_add_record_dependencies.sql
├── 003_add_kanban_config.sql
└── ...
```

### Execution Rules

1. Run on Main process startup before Renderer loads
2. Pre-migration backup: `backups/pre-migration-v{from}-{timestamp}.db`
3. Each migration in transaction
4. `IF NOT EXISTS` for idempotency
5. Verify with `PRAGMA integrity_check` after

---

## Backup & Recovery

### Backup Service

- Schedule: Daily/Weekly/Manual (user config)
- Incremental: Copy changed DB pages + new assets
- Destination: User-selected folder
- Verification: `PRAGMA integrity_check` on restore

### Recovery Points

| Trigger | Recovery Source |
|---|---|
| App crash | WAL replay (automatic) |
| Corruption detected | Latest snapshot + autosave log |
| User error (delete) | Trash (30 days) |
| Major corruption | Scheduled backup |
| Schema migration fail | Pre-migration backup |

---

## Data Integrity Constraints

| Constraint | Enforcement |
|---|---|
| Board title unique in folder | App-level + unique index (partial) |
| No folder cycles | Recursive CTE check on move |
| Item z-index unique per board | App maintains; reindex on conflict |
| Connector source≠target, same board | DB CHECK + app validation |
| Record status matches Kanban columns | App validation on write |
| No circular record dependencies | Graph cycle detection (DFS) |
| Asset hash matches file | Verify on read; GC on mismatch |
| Snapshot data_hash matches | Verify on read |
| Auto snapshots ≤100 per board | Purge job on create |

---

## Performance Indexes

| Index | Purpose |
|---|---|
| `idx_items_board` | Load board items |
| `idx_items_zindex` | Z-order rendering |
| `idx_items_parent` | Frame/group children |
| `idx_connectors_board` | Load board connectors |
| `idx_connectors_source/target` | Routing on move |
| `idx_records_board` | Planning views |
| `idx_records_sort` | Ordered views |
| `idx_snapshots_board` | Version history |
| `idx_autosave_log_board` | Recovery replay |
| `search_index` | Full-text search |

---

## Estimated Storage

| Entity | Count (5k board) | Avg Size | Total |
|---|---|---|---|
| Boards | 1 | 1 KB | 1 KB |
| Items | 5,000 | 2 KB | 10 MB |
| Connectors | 2,000 | 1 KB | 2 MB |
| Records | 500 | 3 KB | 1.5 MB |
| Assets | 200 | 500 KB | 100 MB |
| Snapshots | 100 | 50 KB | 5 MB |
| Search index | — | — | 10 MB |
| **Total DB** | | | **~30 MB** |
| **Total Assets** | | | **~100 MB** |