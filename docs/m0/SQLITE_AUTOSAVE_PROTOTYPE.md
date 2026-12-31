# M0 Prototype: SQLite Autosave & Crash Recovery

Version: 1.0
Date: 2026-12-31

---

## Objective

Validate that the SQLite WAL + synchronous=FULL architecture meets the PRD durability target:
- Autosave within 2 seconds of any change
- No data loss beyond 2 seconds on crash/kill
- WAL recovery works correctly on restart

---

## Prototype Scope

**In Scope**:
- SQLite configuration (WAL, FULL, checkpoints)
- Main process writer queue
- Renderer → Main IPC autosave batching
- Debounce/batch logic (500ms debounce, 2s max age)
- Crash simulation (kill during write)
- Recovery verification
- Performance benchmarks

**Out of Scope**:
- Full schema (use minimal: boards, items, connectors)
- Snapshot system (separate)
- Asset storage
- Migration system

---

## Technical Approach

### 1. SQLite Configuration (Main Process)

```typescript
// main/db.ts
import Database from 'better-sqlite3';
import { app } from 'electron';
import * as path from 'path';

const dbPath = path.join(app.getPath('userData'), 'onepillar.db');
const db = new Database(dbPath);

// Critical PRAGMAs for crash safety
db.pragma('journal_mode = WAL');
db.pragma('synchronous = FULL');
db.pragma('wal_autocheckpoint = 1000');
db.pragma('mmap_size = 268435456'); // 256MB
db.pragma('cache_size = -32768');   // 32MB
db.pragma('page_size = 4096');
db.pragma('foreign_keys = ON');
db.pragma('temp_store = MEMORY');
db.pragma('busy_timeout = 5000');

// Schema (minimal for prototype)
db.exec(`
  CREATE TABLE IF NOT EXISTS boards (
    id TEXT PRIMARY KEY,
    title TEXT NOT NULL,
    created_at INTEGER NOT NULL,
    updated_at INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1
  );
  
  CREATE TABLE IF NOT EXISTS items (
    id TEXT PRIMARY KEY,
    board_id TEXT NOT NULL,
    type TEXT NOT NULL,
    x REAL NOT NULL,
    y REAL NOT NULL,
    width REAL NOT NULL,
    height REAL NOT NULL,
    content TEXT NOT NULL DEFAULT '{}',
    updated_at INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    FOREIGN KEY (board_id) REFERENCES boards(id) ON DELETE CASCADE
  );
  
  CREATE TABLE IF NOT EXISTS connectors (
    id TEXT PRIMARY KEY,
    board_id TEXT NOT NULL,
    source_item_id TEXT NOT NULL,
    target_item_id TEXT NOT NULL,
    path_type TEXT NOT NULL,
    style TEXT NOT NULL DEFAULT '{}',
    updated_at INTEGER NOT NULL,
    version INTEGER NOT NULL DEFAULT 1,
    FOREIGN KEY (board_id) REFERENCES boards(id) ON DELETE CASCADE,
    FOREIGN KEY (source_item_id) REFERENCES items(id) ON DELETE CASCADE,
    FOREIGN KEY (target_item_id) REFERENCES items(id) ON DELETE CASCADE
  );
  
  CREATE TABLE IF NOT EXISTS autosave_log (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    board_id TEXT NOT NULL,
    operations TEXT NOT NULL,
    client_ts INTEGER NOT NULL,
    server_ts INTEGER NOT NULL,
    committed INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY (board_id) REFERENCES boards(id) ON DELETE CASCADE
  );
  
  CREATE INDEX IF NOT EXISTS idx_items_board ON items(board_id);
  CREATE INDEX IF NOT EXISTS idx_connectors_board ON connectors(board_id);
  CREATE INDEX IF NOT EXISTS idx_autosave_log_board ON autosave_log(board_id, server_ts);
  CREATE INDEX IF NOT EXISTS idx_autosave_log_uncommitted ON autosave_log(committed) WHERE committed = 0;
`);
```

### 2. Autosave Writer (Main Process)

```typescript
// main/autosave-writer.ts
interface AutosaveOperation {
  type: 'upsertBoard' | 'deleteBoard' | 'upsertItem' | 'deleteItem' | 'upsertConnector' | 'deleteConnector';
  payload: any;
}

interface AutosaveBatch {
  boardId: string;
  operations: AutosaveOperation[];
  clientTs: number;
}

class AutosaveWriter {
  private queues = new Map<string, AutosaveOperation[]>();
  private timers = new Map<string, NodeJS.Timeout>();
  private processing = new Set<string>();
  private readonly DEBOUNCE_MS = 500;
  private readonly MAX_BATCH_AGE_MS = 2000;
  
  enqueue(batch: AutosaveBatch): void {
    const { boardId, operations, clientTs } = batch;
    
    // Add to queue
    const existing = this.queues.get(boardId) || [];
    this.queues.set(boardId, [...existing, ...operations]);
    
    // Track batch age
    if (!this.timers.has(boardId)) {
      this.timers.set(boardId, setTimeout(() => this.flush(boardId), this.MAX_BATCH_AGE_MS));
    }
    
    // Reset debounce timer
    const debounceTimer = this.debounceTimers.get(boardId);
    if (debounceTimer) clearTimeout(debounceTimer);
    this.debounceTimers.set(boardId, setTimeout(() => this.flush(boardId), this.DEBOUNCE_MS));
  }
  
  private debounceTimers = new Map<string, NodeJS.Timeout>();
  
  async flush(boardId: string): Promise<void> {
    if (this.processing.has(boardId)) return;
    this.processing.add(boardId);
    
    const operations = this.queues.get(boardId) || [];
    this.queues.delete(boardId);
    
    const debounceTimer = this.debounceTimers.get(boardId);
    if (debounceTimer) { clearTimeout(debounceTimer); this.debounceTimers.delete(boardId); }
    
    const maxAgeTimer = this.timers.get(boardId);
    if (maxAgeTimer) { clearTimeout(maxAgeTimer); this.timers.delete(boardId); }
    
    if (operations.length === 0) {
      this.processing.delete(boardId);
      return;
    }
    
    try {
      await this.executeBatch(boardId, operations);
      // Mark log entries committed
      db.prepare('UPDATE autosave_log SET committed = 1 WHERE board_id = ? AND committed = 0').run(boardId);
    } catch (error) {
      console.error('Autosave flush failed:', error);
      // Re-queue for retry
      this.enqueue({ boardId, operations, clientTs: Date.now() });
    } finally {
      this.processing.delete(boardId);
    }
  }
  
  private async executeBatch(boardId: string, operations: AutosaveOperation[]): Promise<void> {
    const insertLog = db.prepare(`
      INSERT INTO autosave_log (board_id, operations, client_ts, server_ts, committed)
      VALUES (?, ?, ?, ?, 0)
    `);
    
    const tx = db.transaction(() => {
      for (const op of operations) {
        this.executeOperation(op);
      }
      // Log the batch
      insertLog.run(boardId, JSON.stringify(operations), operations[0]?.clientTs || Date.now(), Date.now());
    });
    
    tx();
  }
  
  private executeOperation(op: AutosaveOperation): void {
    switch (op.type) {
      case 'upsertBoard':
        db.prepare(`
          INSERT INTO boards (id, title, created_at, updated_at, version)
          VALUES (?, ?, ?, ?, 1)
          ON CONFLICT(id) DO UPDATE SET
            title = excluded.title,
            updated_at = excluded.updated_at,
            version = version + 1
        `).run(op.payload.id, op.payload.title, op.payload.createdAt, op.payload.updatedAt);
        break;
        
      case 'upsertItem':
        db.prepare(`
          INSERT INTO items (id, board_id, type, x, y, width, height, content, updated_at, version)
          VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, 1)
          ON CONFLICT(id) DO UPDATE SET
            x = excluded.x, y = excluded.y,
            width = excluded.width, height = excluded.height,
            content = excluded.content,
            updated_at = excluded.updated_at,
            version = version + 1
        `).run(op.payload.id, op.payload.boardId, op.payload.type, op.payload.x, op.payload.y, 
               op.payload.width, op.payload.height, JSON.stringify(op.payload.content), op.payload.updatedAt);
        break;
        
      case 'deleteItem':
        db.prepare('DELETE FROM items WHERE id = ?').run(op.payload.id);
        break;
        
      case 'upsertConnector':
        db.prepare(`
          INSERT INTO connectors (id, board_id, source_item_id, target_item_id, path_type, style, updated_at, version)
          VALUES (?, ?, ?, ?, ?, ?, ?, 1)
          ON CONFLICT(id) DO UPDATE SET
            path_type = excluded.path_type,
            style = excluded.style,
            updated_at = excluded.updated_at,
            version = version + 1
        `).run(op.payload.id, op.payload.boardId, op.payload.sourceItemId, op.payload.targetItemId,
               op.payload.pathType, JSON.stringify(op.payload.style), op.payload.updatedAt);
        break;
        
      case 'deleteConnector':
        db.prepare('DELETE FROM connectors WHERE id = ?').run(op.payload.id);
        break;
    }
  }
  
  async flushAll(): Promise<void> {
    const boardIds = Array.from(this.queues.keys());
    await Promise.all(boardIds.map(id => this.flush(id)));
  }
  
  async shutdown(): Promise<void> {
    await this.flushAll();
    // Final checkpoint
    db.pragma('wal_checkpoint(TRUNCATE)');
    db.close();
  }
}

export const autosaveWriter = new AutosaveWriter();
```

### 3. IPC Handler (Main Process)

```typescript
// main/ipc/autosave.ts
import { ipcMain } from 'electron';
import { autosaveWriter } from '../autosave-writer';
import { z } from 'zod';

const AutosaveBatchSchema = z.object({
  boardId: z.string().uuid(),
  operations: z.array(z.object({
    type: z.enum(['upsertBoard', 'deleteBoard', 'upsertItem', 'deleteItem', 'upsertConnector', 'deleteConnector']),
    payload: z.any(),
  })),
  clientTs: z.number(),
});

ipcMain.handle('autosave:batch', async (event, payload) => {
  const result = AutosaveBatchSchema.safeParse(payload);
  if (!result.success) {
    throw new Error(`Invalid autosave payload: ${result.error.message}`);
  }
  
  // Verify board exists and not trashed
  const board = db.prepare('SELECT id FROM boards WHERE id = ? AND trashed_at IS NULL').get(result.data.boardId);
  if (!board) throw new Error('Board not found or trashed');
  
  autosaveWriter.enqueue(result.data);
  
  return { success: true, queuedAt: Date.now() };
});

ipcMain.handle('autosave:flush', async (event, boardId: string) => {
  await autosaveWriter.flush(boardId);
  return { success: true, flushedAt: Date.now() });
});
```

### 4. Renderer Autosave Client

```typescript
// renderer/autosave-client.ts
interface PendingEdit {
  boardId: string;
  operations: AutosaveOperation[];
  timestamp: number;
}

class AutosaveClient {
  private pending = new Map<string, PendingEdit>();
  private flushTimer: NodeJS.Timeout | null = null;
  private readonly DEBOUNCE_MS = 500;
  
  enqueueEdit(boardId: string, op: AutosaveOperation): void {
    const existing = this.pending.get(boardId) || { boardId, operations: [], timestamp: Date.now() };
    existing.operations.push(op);
    existing.timestamp = Date.now();
    this.pending.set(boardId, existing);
    
    this.scheduleFlush();
  }
  
  private scheduleFlush(): void {
    if (this.flushTimer) return;
    this.flushTimer = setTimeout(() => this.flush(), this.DEBOUNCE_MS);
  }
  
  private async flush(): Promise<void> {
    this.flushTimer = null;
    
    const batches = Array.from(this.pending.values());
    this.pending.clear();
    
    for (const batch of batches) {
      try {
        await window.onePillar.invoke('autosave:batch', batch);
      } catch (error) {
        console.error('Autosave failed:', error);
        // Re-queue failed operations
        for (const op of batch.operations) {
          this.enqueueEdit(batch.boardId, op);
        }
      }
    }
  }
  
  async forceFlush(boardId: string): Promise<void> {
    const batch = this.pending.get(boardId);
    if (batch) {
      this.pending.delete(boardId);
      await window.onePillar.invoke('autosave:batch', batch);
    }
  }
  
  async shutdown(): Promise<void> {
    // Flush all pending
    await Promise.all(
      Array.from(this.pending.keys()).map(id => this.forceFlush(id))
    );
  }
}

export const autosaveClient = new AutosaveClient();
```

### 5. Crash Simulation Test

```typescript
// tests/m0/crash-recovery.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { spawn, ChildProcess } from 'child_process';
import * as fs from 'fs';
import * as path from 'path';
import Database from 'better-sqlite3';

const TEST_DB = path.join(__dirname, 'test-crash.db');
const APP_PATH = path.join(__dirname, '../../dist/main/index.js'); // Built app

describe('Crash Recovery', () => {
  let child: ChildProcess;
  let db: Database.Database;
  
  beforeEach(() => {
    // Clean test DB
    if (fs.existsSync(TEST_DB)) fs.unlinkSync(TEST_DB);
    if (fs.existsSync(TEST_DB + '-wal')) fs.unlinkSync(TEST_DB + '-wal');
    if (fs.existsSync(TEST_DB + '-shm')) fs.unlinkSync(TEST_DB + '-shm');
    
    // Start app subprocess
    child = spawn(process.execPath, [APP_PATH, '--test-db', TEST_DB], {
      env: { ...process.env, NODE_ENV: 'test' },
    });
    
    // Wait for app ready
    await waitForReady(child);
    
    db = new Database(TEST_DB);
  });
  
  afterEach(() => {
    child.kill('SIGKILL'); // Simulate crash
    db.close();
  });
  
  it('should recover uncommitted writes after crash', async () => {
    // 1. Create board via IPC
    const boardId = await invoke(child, 'board:create', { title: 'Test Board' });
    
    // 2. Rapid edits (simulate continuous editing)
    const edits = 100;
    const startTime = Date.now();
    
    for (let i = 0; i < edits; i++) {
      await invoke(child, 'item:create', {
        boardId,
        type: 'sticky',
        x: i * 10,
        y: i * 10,
        content: { text: `Note ${i}` }
      });
      // Small delay to simulate human typing speed
      if (i % 10 === 0) await wait(10);
    }
    
    const editDuration = Date.now() - startTime;
    console.log(`Edit phase: ${edits} edits in ${editDuration}ms`);
    
    // 3. CRASH - Kill process abruptly
    child.kill('SIGKILL');
    await waitForExit(child);
    
    // 4. Restart - open DB and verify
    const recoveredDb = new Database(TEST_DB);
    
    // Check WAL replayed
    const integrity = recoveredDb.pragma('integrity_check');
    expect(integrity).toBe('ok');
    
    // Check board exists
    const board = recoveredDb.prepare('SELECT * FROM boards WHERE id = ?').get(boardId);
    expect(board).toBeTruthy();
    
    // Check items - should have most edits (within 2s window)
    const items = recoveredDb.prepare('SELECT * FROM items WHERE board_id = ?').all(boardId);
    const itemCount = items.length;
    
    console.log(`Recovered ${itemCount}/${edits} items`);
    
    // Allow up to 2 seconds of data loss
    const maxLoss = Math.ceil(edits * (2000 / editDuration));
    expect(itemCount).toBeGreaterThanOrEqual(edits - maxLoss - 5); // 5 item buffer
    
    recoveredDb.close();
  });
  
  it('should handle power loss during transaction', async () => {
    // Start a large batch
    const boardId = await invoke(child, 'board:create', { title: 'Tx Test' });
    
    // Queue many operations
    for (let i = 0; i < 50; i++) {
      await invoke(child, 'item:create', {
        boardId,
        type: 'shape',
        x: i * 20,
        y: i * 20,
        content: { shapeKind: 'rect' }
      });
    }
    
    // Wait for batch to be in-flight, then kill
    await wait(50);
    child.kill('SIGKILL');
    await waitForExit(child);
    
    // Verify DB integrity
    const recoveredDb = new Database(TEST_DB);
    const integrity = recoveredDb.pragma('integrity_check');
    expect(integrity).toBe('ok');
    
    // Transaction should be atomic - either all or nothing
    const items = recoveredDb.prepare('SELECT COUNT(*) as count FROM items WHERE board_id = ?').get(boardId);
    // Should be 0 (rolled back) or 50 (committed), not partial
    expect([0, 50]).toContain(items.count);
    
    recoveredDb.close();
  });
});
```

---

## Benchmarks

### Benchmark 1: Autosave Latency

```typescript
async function benchAutosaveLatency(): Promise<void> {
  const edits = 200;
  const latencies: number[] = [];
  
  for (let i = 0; i < edits; i++) {
    const start = Date.now();
    await autosaveClient.enqueueEdit('test-board', {
      type: 'upsertItem',
      payload: { id: `item-${i}`, boardId: 'test-board', type: 'sticky', x: 0, y: 0, width: 100, height: 100, content: { text: `Edit ${i}` }, updatedAt: Date.now() }
    });
    // Wait for acknowledgment
    await waitForAutosaveAck();
    latencies.push(Date.now() - start);
  }
  
  const avg = latencies.reduce((a, b) => a + b) / latencies.length;
  const p95 = latencies.sort((a, b) => a - b)[Math.floor(latencies.length * 0.95)];
  const max = Math.max(...latencies);
  
  console.log(`Autosave latency: avg=${avg}ms, p95=${p95}ms, max=${max}ms`);
  
  // Assertions
  expect(avg).toBeLessThan(500); // Debounce target
  expect(p95).toBeLessThan(1000);
  expect(max).toBeLessThan(2000); // PRD target
}
```

### Benchmark 2: Write Throughput

```typescript
async function benchWriteThroughput(): Promise<void> {
  const ops = 1000;
  const start = Date.now();
  
  const tx = db.transaction(() => {
    for (let i = 0; i < ops; i++) {
      db.prepare('INSERT INTO items (id, board_id, type, x, y, width, height, content, updated_at) VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?)')
        .run(`item-${i}`, 'bench-board', 'sticky', i, i, 100, 100, '{}', Date.now());
    }
  });
  
  tx();
  const duration = Date.now() - start;
  const opsPerSec = (ops / duration) * 1000;
  
  console.log(`Write throughput: ${opsPerSec.toFixed(0)} ops/sec`);
  expect(opsPerSec).toBeGreaterThan(10000); // Should be very fast with WAL
}
```

### Benchmark 3: Checkpoint Performance

```typescript
async function benchCheckpoint(): Promise<void> {
  // Generate 10MB WAL
  await generateWalData(10 * 1024 * 1024);
  
  const start = Date.now();
  db.pragma('wal_checkpoint(TRUNCATE)');
  const duration = Date.now() - start;
  
  console.log(`Checkpoint 10MB WAL: ${duration}ms`);
  expect(duration).toBeLessThan(100); // Should be fast
}
```

---

## Test Matrix

| Test | Description | Pass Criteria |
|---|---|---|
| **Normal autosave** | Single edit → flush | Committed ≤2s |
| **Burst edits** | 100 edits in 1s | All committed ≤2s after last |
| **Continuous edits** | 30s continuous typing | No data loss >2s |
| **Crash during write** | Kill during transaction | DB intact, atomic |
| **Power loss sim** | `sync` + SIGKILL | DB intact on restart |
| **WAL recovery** | Corrupt -wal manually | Auto-recovery on open |
| **Concurrent read/write** | 10 readers + writer | No blocked readers |
| **Large batch** | 1000 ops in batch | <100ms transaction |
| **Shutdown flush** | App quit with pending | All flushed, checkpoint |

---

## Success Criteria

- [ ] All test matrix tests pass
- [ ] Autosave latency: avg <500ms, max <2000ms
- [ ] Write throughput: >10,000 ops/sec
- [ ] Checkpoint 10MB: <100ms
- [ ] Crash recovery: ≤2s data loss in all scenarios
- [ ] DB integrity: always "ok" after recovery
- [ ] No memory leaks in writer queue
- [ ] IPC overhead <5ms per batch

---

## Risks & Mitigations

| Risk | Mitigation |
|---|---|
| IPC serialization bottleneck | Batch operations, structured clone |
| Main process writer queue backup | Monitor queue depth, alert if >1000 |
| WAL growth on long sessions | Auto-checkpoint 1000 pages + manual on idle |
| `synchronous=FULL` slow on HDD | Document SSD requirement; HDD users get slower autosave |
| Autosave log grows unbounded | Prune committed entries >24h old |

---

## Timeline

| Week | Deliverable |
|---|---|
| 1 | SQLite config, schema, basic writer |
| 2 | IPC integration, renderer client, debounce |
| 3 | Crash simulation tests, recovery verification |
| 4 | Benchmarks, tuning, documentation |

---

## Output

Report: `m0-sqlite-autosave-report.md` with:
- Benchmark results
- Crash test results (table)
- Latency distribution graphs
- Recovery verification logs
- Go/No-go for production architecture