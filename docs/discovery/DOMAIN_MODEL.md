# Domain Model — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Overview

The domain model captures the core entities, their relationships, invariants, and lifecycle rules for OnePillar. All entities persist in SQLite with content-addressed assets stored on disk.

---

## Entity Definitions

### 1. Board

**Purpose**: Top-level container for all user content.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Unique identifier |
| title | TEXT | NOT NULL, ≤255 | User-visible name |
| folder_id | UUID | FK→Folder.id, NULL | Parent folder |
| tags | TEXT[] | JSON array | User-defined tags |
| is_favorite | BOOLEAN | DEFAULT false | Favorite flag |
| thumbnail_hash | UUID | FK→Asset.hash, NULL | Thumbnail asset |
| created_at | INTEGER | NOT NULL, Unix ms | Creation timestamp |
| updated_at | INTEGER | NOT NULL, Unix ms | Last modification |
| trashed_at | INTEGER | NULL | Soft delete timestamp |
| version | INTEGER | DEFAULT 1 | Optimistic lock |

**Relationships**:
- One Board → Many Items (1:N)
- One Board → Many Connectors (1:N)
- One Board → Many Records (1:N)
- One Board → Many Snapshots (1:N)
- One Board → One Folder (N:1)
- One Board → One Thumbnail Asset (N:1)

**Invariants**:
- `updated_at` ≥ `created_at`
- `trashed_at` IS NULL OR `trashed_at` > `updated_at`
- Title unique within folder (per user)

**Lifecycle**:
1. CREATE → `created_at = updated_at = now()`, `trashed_at = NULL`
2. EDIT → `updated_at = now()`, version++
3. TRASH → `trashed_at = now()`
4. RESTORE → `trashed_at = NULL`, `updated_at = now()`
5. PURGE (after 30 days in trash) → Hard delete + cascade

---

### 2. Folder

**Purpose**: Hierarchical organization of boards.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Unique identifier |
| name | TEXT | NOT NULL, ≤100 | Folder name |
| parent_id | UUID | FK→Folder.id, NULL | Parent folder (nesting) |
| sort_order | INTEGER | DEFAULT 0 | Display order |
| created_at | INTEGER | NOT NULL | Creation timestamp |
| updated_at | INTEGER | NOT NULL | Last modification |

**Relationships**:
- One Folder → Many Boards (1:N)
- One Folder → Many Child Folders (1:N)
- One Folder → One Parent Folder (N:1, recursive)

**Invariants**:
- No cycles in folder hierarchy (parent_id ≠ id, no descendant as ancestor)
- `sort_order` unique among siblings

---

### 3. Item (Canvas Object)

**Purpose**: Any visual object on the canvas (sticky, shape, text, frame, image, PDF, document, freehand, mind map node, etc.)

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Unique identifier |
| board_id | UUID | FK→Board.id, NOT NULL | Owning board |
| type | TEXT | NOT NULL, ENUM | Object type (see types below) |
| x | REAL | NOT NULL | X position (canvas coords) |
| y | REAL | NOT NULL | Y position (canvas coords) |
| width | REAL | NOT NULL, >0 | Width |
| height | REAL | NOT NULL, >0 | Height |
| rotation | REAL | DEFAULT 0 | Rotation in degrees |
| z_index | INTEGER | NOT NULL | Stacking order |
| parent_id | UUID | FK→Item.id, NULL | Parent (frame, group) |
| style | TEXT | JSON | Visual style (colors, stroke, font, etc.) |
| content | TEXT | JSON | Type-specific content |
| is_locked | BOOLEAN | DEFAULT false | Locked from selection/move |
| is_visible | BOOLEAN | DEFAULT true | Visibility toggle |
| created_at | INTEGER | NOT NULL | Creation timestamp |
| updated_at | INTEGER | NOT NULL | Last modification |
| version | INTEGER | DEFAULT 1 | Optimistic lock |

**Item Types** (type enum):
| Type | Description | Content Schema |
|---|---|---|
| `sticky` | Sticky note | `{ text: string, color: string, autoFit: boolean }` |
| `shape` | Vector shape | `{ shapeKind: 'rect'|'ellipse'|'diamond'|'triangle'|'arrow'|'line'|'rounded-rect', ... }` |
| `text` | Text block | `{ text: string, formatting: ... }` |
| `frame` | Frame container | `{ title: string, order: UUID[] }` |
| `image` | Raster image | `{ assetHash: UUID, mimeType: string, naturalWidth: int, naturalHeight: int }` |
| `pdf` | PDF document | `{ assetHash: UUID, pageCount: int, currentPage: int, dpi: int }` |
| `document` | Rich text (Tiptap) | `{ jsonContent: TiptapJSON, ... }` |
| `freehand` | Pen/highlighter stroke | `{ points: Point[], pressure: float[], tool: 'pen'|'highlighter', color: string, width: float }` |
| `mindmap` | Mind map node | `{ text: string, level: int, children: UUID[], collapsed: boolean }` |
| `connector-label` | Label on connector | `{ text: string, connectorId: UUID, offset: float }` |

**Relationships**:
- One Item → Many Connectors as source (1:N)
- One Item → Many Connectors as target (1:N)
- One Item → One Parent Item (N:1, recursive for frames/groups)
- One Item → Many Child Items (1:N)
- One Item → Zero/One Asset (N:1 for image/pdf)

**Invariants**:
- `width > 0`, `height > 0`
- `z_index` unique per board (or total order maintained)
- If `parent_id` set → parent is `frame` or `group` type
- Frame children positions relative to frame origin
- Locked items excluded from marquee select
- `updated_at` ≥ `created_at`

**Lifecycle**:
1. CREATE → position, defaults, `z_index = max+1`
2. MOVE/RESIZE/ROTATE → `updated_at = now()`, version++
3. STYLE/CONTENT EDIT → `updated_at = now()`, version++
4. GROUP → new parent `group` item created, children `parent_id` updated
5. LOCK/UNLOCK → `is_locked` toggle
6. DELETE → hard delete (or move to board trash P2); children reparented or deleted

---

### 4. Connector

**Purpose**: Visual connection between two items at anchor points.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Unique identifier |
| board_id | UUID | FK→Board.id, NOT NULL | Owning board |
| source_item_id | UUID | FK→Item.id, NOT NULL | Source item |
| source_anchor | TEXT | NOT NULL | Anchor spec (see below) |
| target_item_id | UUID | FK→Item.id, NOT NULL | Target item |
| target_anchor | TEXT | NOT NULL | Anchor spec |
| path_type | TEXT | NOT NULL, ENUM | `straight` \| `elbow` \| `curved` |
| waypoints | TEXT | JSON array | Manual waypoints (optional) |
| style | TEXT | JSON | Stroke, arrowheads, label |
| label | TEXT | NULL | Optional label text |
| label_position | REAL | DEFAULT 0.5 | 0–1 along path |
| z_index | INTEGER | NOT NULL | Stacking order |
| created_at | INTEGER | NOT NULL | Creation timestamp |
| updated_at | INTEGER | NOT NULL | Last modification |
| version | INTEGER | DEFAULT 1 | Optimistic lock |

**Anchor Spec Format**: `{ type: 'preset'|'custom', value: 'top'|'bottom'|'left'|'right'|'center'|'top-left'|... \| { x: float, y: float } }`

**Style JSON**: `{ strokeColor, strokeWidth, strokeStyle, sourceArrowhead, targetArrowhead, labelBackground }`

**Relationships**:
- One Connector → One Source Item (N:1)
- One Connector → One Target Item (N:1)

**Invariants**:
- `source_item_id` ≠ `target_item_id` (no self-loops)
- Both items belong to same `board_id`
- If source or target deleted → connector deleted (cascade)
- `updated_at` ≥ `created_at`

**Lifecycle**:
1. CREATE → compute initial path, `z_index = max+1`
2. SOURCE/TARGET MOVE → router recalculates path, `updated_at = now()`
3. STYLE EDIT → `updated_at = now()`
4. DELETE → hard delete

---

### 5. Record (Planning Data)

**Purpose**: Single source of truth for cards across Kanban, Table, Timeline views.

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Unique identifier |
| board_id | UUID | FK→Board.id, NOT NULL | Owning board |
| fields | TEXT | NOT NULL, JSON | All field values (see schema) |
| sort_order | INTEGER | DEFAULT 0 | Global order for views |
| created_at | INTEGER | NOT NULL | Creation timestamp |
| updated_at | INTEGER | NOT NULL | Last modification |
| version | INTEGER | DEFAULT 1 | Optimistic lock |

**Fields JSON Schema**:
```json
{
  "title": "string (required)",
  "description": "TiptapJSON (rich text)",
  "status": "string (column ID)",
  "dueDate": "integer (Unix ms, nullable)",
  "tags": "string[]",
  "checklist": [{ "id": "uuid", "text": "string", "done": "boolean" }],
  "priority": "'low'|'medium'|'high'|'critical'",
  "assignee": "string (user name, single-user)",
  "estimate": "number (story points/hours)",
  "startDate": "integer (Unix ms, nullable)",
  "dependencies": "string[] (record IDs)",
  "customFields": "{ key: value }"
}
```

**Relationships**:
- One Record → One Board (N:1)
- Many Records → Many Records (dependencies, N:M via `dependencies` array)

**Invariants**:
- `title` non-empty
- `status` matches a column in board's Kanban config
- `dependencies` contain only valid record IDs in same board
- No circular dependencies (validated on write)
- `updated_at` ≥ `created_at`

**Lifecycle**:
1. CREATE → `sort_order = max+1`, defaults
2. FIELD EDIT → `updated_at = now()`, version++, **sync to all views**
3. STATUS CHANGE → Kanban column update, `updated_at = now()`
4. DEPENDENCY ADD/REMOVE → validate acyclic, `updated_at = now()`
5. DELETE → hard delete, remove from dependencies

---

### 6. Asset

**Purpose**: Content-addressed storage for images, PDFs, and other binary files.

| Field | Type | Constraints | Description |
|---|---|---|---|
| hash | TEXT | PK, NOT NULL | SHA-256 hex (content address) |
| mime_type | TEXT | NOT NULL | MIME type |
| path | TEXT | NOT NULL | Relative path in assets folder |
| size | INTEGER | NOT NULL, >0 | File size in bytes |
| ref_count | INTEGER | DEFAULT 1 | Reference count (boards + items) |
| created_at | INTEGER | NOT NULL | First ingestion timestamp |

**Relationships**:
- Many Items → One Asset (N:1 for image/pdf types)
- Many Boards → One Asset (thumbnails)

**Invariants**:
- `hash` = SHA-256(file at `path`)
- `ref_count` ≥ 1 while referenced
- File exists at `path` if `ref_count` > 0
- Orphaned assets (ref_count = 0) → garbage collected on backup/schedule

**Lifecycle**:
1. INGEST → compute hash, check existing, copy to assets/{hash[0:2]}/{hash}, ref_count++
2. REFERENCE → ref_count++
3. DEREFERENCE → ref_count--
4. GC → if ref_count = 0 for >30 days → delete file, drop row

---

### 7. Snapshot

**Purpose**: Board version history (auto + named).

| Field | Type | Constraints | Description |
|---|---|---|---|
| id | UUID | PK, NOT NULL | Unique identifier |
| board_id | UUID | FK→Board.id, NOT NULL | Owning board |
| name | TEXT | NULL | User-given name (NULL = auto) |
| data | TEXT | NOT NULL, JSON | Serialized board state (items, connectors, records, metadata) |
| data_hash | TEXT | NOT NULL | SHA-256 of data (deduplication) |
| size | INTEGER | NOT NULL | JSON byte size |
| created_at | INTEGER | NOT NULL | Snapshot timestamp |
| is_auto | BOOLEAN | DEFAULT true | Auto vs named |

**Relationships**:
- One Snapshot → One Board (N:1)

**Invariants**:
- `data_hash` = SHA-256(`data`)
- Auto snapshots: triggered on significant change (threshold: 50 edits or 5 min)
- Named snapshots: user-initiated
- Max 100 auto snapshots per board (FIFO purge)
- Named snapshots never auto-purged

**Lifecycle**:
1. AUTO CAPTURE → serialize board, hash, store if different from last
2. NAMED CAPTURE → serialize, store with name
3. RESTORE → deserialize data, replace board state (with confirmation)
4. PURGE (auto) → delete oldest when >100

---

### 8. Settings (Application & User Preferences)

**Purpose**: Persisted configuration.

| Field | Type | Constraints | Description |
|---|---|---|---|
| key | TEXT | PK, NOT NULL | Setting key (namespaced) |
| value | TEXT | NOT NULL, JSON | Setting value |
| scope | TEXT | NOT NULL, ENUM | `app` \| `user` |

**Key Namespaces**:
- `app.*`: Window bounds, recent folders, backup path
- `ui.theme`: `light` \| `dark` \| `system`
- `ui.accentColor`: hex
- `canvas.gridSize`: int
- `canvas.snapEnabled`: boolean
- `canvas.autoFitSticky`: boolean
- `editor.fontFamily`: string
- `editor.fontSize`: int
- `shortcuts.*`: key→command mapping
- `backup.folder`: path
- `backup.schedule`: `daily` \| `weekly` \| `manual`
- `language`: `ar` \| `en` \| `system`

---

### 9. KanbanConfig (Board-level)

**Purpose**: Kanban column definitions per board.

| Field | Type | Constraints | Description |
|---|---|---|---|
| board_id | UUID | PK, FK→Board.id | Owning board |
| columns | TEXT | NOT NULL, JSON | Array of column defs |
| updated_at | INTEGER | NOT NULL | Last modification |

**Column Def**:
```json
{ "id": "uuid", "name": "string", "wipLimit": "int|null", "color": "hex|null", "sortOrder": "int" }
```

---

## Relationship Diagram (Mermaid)

```mermaid
erDiagram
    FOLDER ||--o{ BOARD : contains
    FOLDER ||--o{ FOLDER : "parent"
    BOARD ||--o{ ITEM : owns
    BOARD ||--o{ CONNECTOR : owns
    BOARD ||--o{ RECORD : owns
    BOARD ||--o{ SNAPSHOT : has
    BOARD ||--o| KANBAN_CONFIG : config
    BOARD }|--o{ ASSET : thumbnail
    ITEM ||--o{ ITEM : "parent (frame/group)"
    ITEM ||--o{ CONNECTOR : "source"
    ITEM ||--o{ CONNECTOR : "target"
    ITEM }|--o{ ASSET : "image/pdf"
    RECORD }|--o{ RECORD : "dependencies"
    SNAPSHOT }|--o{ BOARD : "restores"
```

---

## Key Invariants Summary

| Invariant | Scope | Enforcement |
|---|---|---|
| Board title unique in folder | Board | DB unique index + app check |
| No folder cycles | Folder | Recursive CTE check on move |
| Item z-index total order per board | Item | App-maintained; reindex on conflict |
| Connector source≠target, same board | Connector | DB check constraint + app |
| Record status matches Kanban column | Record | App validation on write |
| No circular record dependencies | Record | Graph cycle detection on write |
| Asset hash matches file | Asset | Verify on read; GC on mismatch |
| Snapshot data_hash matches data | Snapshot | Verify on read |
| Auto snapshots ≤100 per board | Snapshot | Purge job on create |
| Settings key unique per scope | Settings | DB PK |

---

## Domain Services (Behavioral Contracts)

### BoardService
- `createBoard(title, folderId?): Board`
- `getBoard(id): Board`
- `listBoards(filter): Board[]`
- `updateBoard(id, changes): Board`
- `trashBoard(id): void`
- `restoreBoard(id): void`
- `duplicateBoard(id): Board`
- `exportBoard(id): LBoardFile`
- `importBoard(file): Board`

### ItemService
- `createItem(boardId, type, position, content?): Item`
- `getItem(id): Item`
- `updateItem(id, changes): Item`
- `moveItem(id, x, y): Item`
- `resizeItem(id, w, h): Item`
- `rotateItem(id, degrees): Item`
- `setZIndex(id, index): void`
- `groupItems(itemIds): Item` (returns group)
- `ungroupItem(groupId): Item[]`
- `lockItem(id): void`
- `deleteItem(id): void`

### ConnectorService
- `createConnector(boardId, source, target, anchors, style?): Connector`
- `updateConnector(id, changes): Connector`
- `recalculatePath(connectorId): void` (called on source/target move)
- `deleteConnector(id): void`

### RecordService
- `createRecord(boardId, fields): Record`
- `updateRecord(id, fields): Record` (syncs to all views)
- `deleteRecord(id): void`
- `addDependency(recordId, dependsOnId): void`
- `removeDependency(recordId, dependsOnId): void`
- `getRecordsForBoard(boardId): Record[]`

### SnapshotService
- `createAutoSnapshot(boardId): Snapshot`
- `createNamedSnapshot(boardId, name): Snapshot`
- `listSnapshots(boardId): Snapshot[]`
- `restoreSnapshot(snapshotId): Board`
- `purgeOldAutoSnapshots(boardId): void`

### AssetService
- `ingestAsset(filePath, mimeType): Asset`
- `getAsset(hash): Asset`
- `referenceAsset(hash): void`
- `dereferenceAsset(hash): void`
- `garbageCollect(): void`

### SearchService
- `indexBoard(boardId): void`
- `search(query, filters): SearchResult[]`
- `reindexAll(): void`

---

## TypeScript Interface Definitions (Reference)

```typescript
// packages/domain/src/entities.ts

type UUID = string & { readonly __brand: unique symbol };

interface Board {
  id: UUID;
  title: string;
  folderId: UUID | null;
  tags: string[];
  isFavorite: boolean;
  thumbnailHash: UUID | null;
  createdAt: number;
  updatedAt: number;
  trashedAt: number | null;
  version: number;
}

interface Item {
  id: UUID;
  boardId: UUID;
  type: ItemType;
  x: number;
  y: number;
  width: number;
  height: number;
  rotation: number;
  zIndex: number;
  parentId: UUID | null;
  style: ItemStyle;
  content: ItemContent;
  isLocked: boolean;
  isVisible: boolean;
  createdAt: number;
  updatedAt: number;
  version: number;
}

type ItemType = 
  | 'sticky' | 'shape' | 'text' | 'frame' 
  | 'image' | 'pdf' | 'document' 
  | 'freehand' | 'mindmap' | 'connector-label';

interface Connector {
  id: UUID;
  boardId: UUID;
  sourceItemId: UUID;
  sourceAnchor: AnchorSpec;
  targetItemId: UUID;
  targetAnchor: AnchorSpec;
  pathType: 'straight' | 'elbow' | 'curved';
  waypoints: Point[];
  style: ConnectorStyle;
  label: string | null;
  labelPosition: number;
  zIndex: number;
  createdAt: number;
  updatedAt: number;
  version: number;
}

interface Record {
  id: UUID;
  boardId: UUID;
  fields: RecordFields;
  sortOrder: number;
  createdAt: number;
  updatedAt: number;
  version: number;
}

interface Asset {
  hash: string; // SHA-256 hex
  mimeType: string;
  path: string;
  size: number;
  refCount: number;
  createdAt: number;
}

interface Snapshot {
  id: UUID;
  boardId: UUID;
  name: string | null;
  data: BoardSnapshotData;
  dataHash: string;
  size: number;
  createdAt: number;
  isAuto: boolean;
}
```

---

## Migration Strategy

Each schema change → migration file with:
- `up(sql)` — forward migration
- `down(sql)` — rollback (for dev only)
- Pre-migration backup: `.bak` file with timestamp
- Migration runs in Main process on app startup before renderer loads
- Version tracked in `PRAGMA user_version`

Initial schema version: 1