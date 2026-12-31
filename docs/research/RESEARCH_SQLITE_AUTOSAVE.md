# Research: SQLite Autosave & Crash Recovery — OnePillar

Date: 2026-12-31
Status: Complete

---

## Executive Summary

**Architecture**: SQLite in WAL mode (`PRAGMA journal_mode=WAL`) + `synchronous=FULL` + automatic checkpointing. Main process owns DB; renderer communicates via typed IPC. Autosave debounced at 500ms, batched writes, ≤2s durability target.

**Key finding**: WAL mode allows concurrent readers during writes. `synchronous=FULL` ensures durability on power loss. Pre-migration backup + snapshots provide defense-in-depth.

---

## SQLite Configuration for Crash Safety

### PRAGMA Settings (Applied on Every Connection)

```sql
-- Write-Ahead Logging: enables concurrent readers, faster writes
PRAGMA journal_mode = WAL;

-- Full fsync on every transaction commit (durability)
PRAGMA synchronous = FULL;

-- Auto-checkpoint every 1000 pages (~1MB) to prevent WAL unbounded growth
PRAGMA wal_autocheckpoint = 1000;

-- Memory-mapped I/O for faster reads (256MB)
PRAGMA mmap_size = 268435456;

-- Page size 4KB (default, good for SSD)
PRAGMA page_size = 4096;

-- Cache size: 32MB (negative = KB)
PRAGMA cache_size = -32768;

-- Foreign keys enforced
PRAGMA foreign_keys = ON;

-- Temp store in memory
PRAGMA temp_store = MEMORY;

-- Busy timeout: 5 seconds
PRAGMA busy_timeout = 5000;
```

### Why WAL + FULL?

| Mode | Readers During Write | Durability (Power Loss) | Write Speed |
|---|---|---|---|
| DELETE (default) | Blocked | Full | Baseline |
| WAL + NORMAL | **Concurrent** | Possible last transaction loss | Fast |
| **WAL + FULL** | **Concurrent** | **Full** | **Fast** |

**WAL + FULL** is the only mode giving both concurrency AND full durability.

---

## Autosave Architecture

### Data Flow

```
Renderer (edits)
       │
       ▼
┌──────────────────┐
│ Debounce Queue   │  500ms debounce per board
│ (in-memory)      │  Batches rapid edits
└────────┬─────────┘
         │ Batch ready
         ▼
┌──────────────────┐
│ IPC: autosave:batch │  Typed payload: { boardId, operations[] }
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Main Process     │  Single writer (serialized)
│ Writer Queue     │  Transaction per batch
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ SQLite (WAL)     │  BEGIN IMMEDIATE
│ Transaction      │  Execute operations
│                  │  COMMIT
└────────┬─────────┘
         │
         ▼
┌──────────────────┐
│ Checkpoint       │  Background (wal_autocheckpoint)
│ (async)          │  Or manual on idle
└──────────────────┘
```

### Debounce Strategy

| Edit Pattern | Behavior |
|---|---|
| Single edit | Queued, flushed at 500ms or next edit |
| Burst (typing, drag) | Coalesced into single transaction |
| Continuous (30s+) | Flush every 500ms regardless |
| App focus lost | Immediate flush |
| Before quit | Immediate flush + checkpoint |

**Target**: ≤2s from last edit to durable commit.

### IPC Contract (Main ↔ Renderer)

```typescript
// Renderer → Main
interface AutosaveBatchRequest {
  boardId: UUID;
  operations: AutosaveOperation[];
  timestamp: number; // client timestamp for ordering
}

type AutosaveOperation =
  | { type: 'upsertItem'; item: Item }
  | { type: 'deleteItem'; itemId: UUID }
  | { type: 'upsertConnector'; connector: Connector }
  | { type: 'deleteConnector'; connectorId: UUID }
  | { type: 'upsertRecord'; record: Record }
  | { type: 'deleteRecord'; recordId: UUID }
  | { type: 'updateBoard'; boardId: UUID; changes: Partial<Board> };

// Main → Renderer
interface AutosaveBatchResponse {
  success: boolean;
  committedAt: number; // server timestamp
  version: number; // board version after commit
}
```

---

## Crash Recovery Mechanisms

### 1. WAL Recovery (Automatic)

On SQLite open:
- If `db-wal` exists → replay frames to `db`
- If `db-shm` exists → shared memory for readers
- **No manual intervention needed**

### 2. Autosave Checkpoint Verification

On startup:
```sql
-- Verify WAL checkpointed recently
PRAGMA wal_checkpoint(PASSIVE);
-- Check for corruption
PRAGMA integrity_check;
-- If corruption: restore from latest snapshot
```

### 3. Snapshot-Based Recovery (WS-4)

| Trigger | Action |
|---|---|
| Auto-snapshot | Every 50 edits OR 5 minutes (whichever first) |
| Named snapshot | User-initiated |
| Pre-migration | Before any schema migration |
| App close | Final snapshot |

**Recovery**: On corruption detection → restore latest snapshot → replay autosave log since snapshot.

### 4. Autosave Log (Write-Ahead Log for Application)

Separate from SQLite WAL — application-level operation log for replay:

```sql
CREATE TABLE autosave_log (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  board_id UUID NOT NULL,
  operations JSON NOT NULL, -- same as IPC payload
  client_ts INTEGER NOT NULL,
  server_ts INTEGER NOT NULL,
  committed BOOLEAN DEFAULT 0
);
```

On startup: find uncommitted log entries → replay in order.

---

## Migration Strategy (Domain Model § Migration Strategy)

### Migration Framework

```typescript
interface Migration {
  version: number; // target user_version
  up: (db: Database) => Promise<void>;
  down?: (db: Database) => Promise<void>; // dev only
  description: string;
}

const migrations: Migration[] = [
  { version: 1, up: createInitialSchema, description: 'Initial schema' },
  { version: 2, up: addRecordDependencies, description: 'PL-4 dependencies' },
  // ...
];
```

### Migration Execution (Main Process, Before Renderer Load)

```typescript
async function runMigrations(db: Database): Promise<void> {
  const current = db.pragma('user_version') as number;
  const target = CURRENT_SCHEMA_VERSION;
  
  if (current >= target) return;
  
  // PRE-MIGRATION BACKUP
  const backupPath = `backups/pre-migration-v${current}-${Date.now()}.db`;
  await db.backup(backupPath);
  // Retain last 5 backups
  await pruneBackups(5);
  
  // RUN MIGRATIONS IN ORDER
  for (const m of migrations.filter(m => m.version > current)) {
    await db.transaction(async () => {
      await m.up(db);
      db.pragma(`user_version = ${m.version}`);
    });
  }
  
  // VERIFY
  await db.pragma('integrity_check');
}
```

### Migration Safety Rules

1. **Never drop columns** — add new, deprecate old
2. **Never rename tables** — create new, copy, drop old
3. **Use `IF NOT EXISTS`** — idempotent
4. **Wrap in transaction** — atomic
5. **Test v1→vN** — automated in CI

---

## Performance Benchmarks (Target)

| Operation | Target | Measurement |
|---|---|---|
| Single upsert (item) | <1ms | 1000 iterations |
| Batch 100 ops | <10ms | Transaction overhead |
| Board load (5k items) | <500ms | Deserialize + hydrate |
| Checkpoint (1MB WAL) | <50ms | Background |
| Integrity check (100MB) | <2s | Startup only |
| Migration (v1→v2) | <1s | Schema only |
| Backup (100MB) | <3s | SQLite backup API |

---

## M0 Validation Tests

| Test | Method | Pass Criteria |
|---|---|---|
| Autosave latency | 100 rapid edits | All committed ≤2s after last |
| Crash during write | Kill process mid-transaction | DB intact, ≤2s loss |
| Power loss simulation | `sync` + kill -9 | DB intact on restart |
| WAL recovery | Corrupt db-wal manually | Auto-recovery on open |
| Migration v1→v2 | Run migration | Data intact, backup exists |
| Concurrent read/write | 10 readers + writer | No blocked readers |
| Large board backup | 100MB DB | <3s, verified restore |

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| WAL file grows unbounded | `wal_autocheckpoint=1000` + manual checkpoint on idle |
| `synchronous=FULL` slow on HDD | Target is SSD; HDD users get slower autosave (documented) |
| Migration fails mid-way | Transaction rollback + backup restore |
| Autosave log grows large | Prune committed entries >24h old |
| IPC serialization overhead | Batch operations; use structured clone |

---

## Decision

**Proceed with**: SQLite WAL + `synchronous=FULL` + debounced batch writer in Main process + snapshot recovery + pre-migration backups.

**ADR Reference**: ADR-0002 (Autosave Architecture), ADR-0003 (Portability Format includes schema version)