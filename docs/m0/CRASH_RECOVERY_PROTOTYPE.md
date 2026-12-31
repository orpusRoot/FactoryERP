# M0 Prototype: Crash Recovery Validation

Version: 1.0
Date: 2026-12-31

---

## Objective

Validate that the crash recovery system meets PRD requirements:
- No work lost beyond 2 seconds after crash/kill (NF-9, G3)
- Database integrity maintained (WAL replay)
- Snapshot-based recovery for corruption scenarios
- Graceful startup after abnormal termination

---

## Prototype Scope

**In Scope**:
- WAL automatic recovery on startup
- Autosave log replay for uncommitted operations
- Snapshot restore (auto + named)
- Pre-migration backup verification
- Chaos testing (kill during various operations)
- Integrity verification

**Out of Scope**:
- Full schema migration testing
- Asset recovery (separate)
- Backup service (WS-8)
- Version history UI

---

## Recovery Architecture

### 1. Startup Recovery Sequence

```typescript
// main/recovery.ts
import Database from 'better-sqlite3';
import { app } from 'electron';
import * as fs from 'fs';
import * as path from 'path';

interface RecoveryResult {
  success: boolean;
  recoveredFrom: 'wal' | 'snapshot' | 'backup' | 'clean';
  dataLossEstimateMs: number;
  details: string[];
}

async function runStartupRecovery(db: Database.Database): Promise<RecoveryResult> {
  const details: string[] = [];
  let recoveredFrom: RecoveryResult['recoveredFrom'] = 'clean';
  let dataLossEstimateMs = 0;
  
  // 1. Check database integrity
  const integrity = db.pragma('integrity_check');
  if (integrity !== 'ok') {
    details.push(`Corruption detected: ${integrity}`);
    return await recoverFromCorruption(db, details);
  }
  
  // 2. Check for WAL file (uncommitted transactions)
  const walPath = dbPath + '-wal';
  const shmPath = dbPath + '-shm';
  
  if (fs.existsSync(walPath)) {
    const walSize = fs.statSync(walPath).size;
    details.push(`WAL file found (${walSize} bytes) - SQLite will auto-replay`);
    recoveredFrom = 'wal';
    
    // Estimate data loss from autosave_log
    dataLossEstimateMs = await estimateDataLoss(db);
    details.push(`Estimated data loss: ${dataLossEstimateMs}ms`);
  }
  
  // 3. Replay uncommitted autosave_log entries
  const uncommitted = db.prepare(`
    SELECT * FROM autosave_log 
    WHERE committed = 0 
    ORDER BY server_ts ASC
  `).all();
  
  if (uncommitted.length > 0) {
    details.push(`Replaying ${uncommitted.length} uncommitted autosave batches`);
    await replayAutosaveLog(db, uncommitted);
    recoveredFrom = 'wal';
  }
  
  // 4. Checkpoint WAL to clean state
  db.pragma('wal_checkpoint(TRUNCATE)');
  details.push('WAL checkpointed');
  
  // 5. Prune old autosave_log entries
  const pruned = db.prepare(`
    DELETE FROM autosave_log 
    WHERE committed = 1 AND server_ts < ?
  `).run(Date.now() - 24 * 60 * 60 * 1000).changes;
  
  if (pruned > 0) {
    details.push(`Pruned ${pruned} old autosave log entries`);
  }
  
  return {
    success: true,
    recoveredFrom,
    dataLossEstimateMs,
    details,
  };
}

async function recoverFromCorruption(db: Database.Database, details: string[]): Promise<RecoveryResult> {
  // 1. Try latest snapshot
  const latestSnapshot = db.prepare(`
    SELECT * FROM snapshots 
    WHERE board_id = ? 
    ORDER BY created_at DESC 
    LIMIT 1
  `).get(currentBoardId);
  
  if (latestSnapshot) {
    details.push(`Restoring from snapshot: ${latestSnapshot.name || 'auto'} (${latestSnapshot.created_at})`);
    await restoreFromSnapshot(db, latestSnapshot);
    
    // Replay autosave_log since snapshot
    const sinceSnapshot = db.prepare(`
      SELECT * FROM autosave_log 
      WHERE board_id = ? AND server_ts > ?
      ORDER BY server_ts ASC
    `).all(currentBoardId, latestSnapshot.created_at);
    
    if (sinceSnapshot.length > 0) {
      details.push(`Replaying ${sinceSnapshot.length} operations since snapshot`);
      await replayAutosaveLog(db, sinceSnapshot);
    }
    
    return {
      success: true,
      recoveredFrom: 'snapshot',
      dataLossEstimateMs: Date.now() - latestSnapshot.created_at,
      details,
    };
  }
  
  // 2. Try pre-migration backup
  const backupDir = path.join(app.getPath('userData'), 'backups');
  const backups = fs.readdirSync(backupDir)
    .filter(f => f.startsWith('pre-migration-'))
    .sort()
    .reverse();
  
  if (backups.length > 0) {
    const latestBackup = backups[0];
    details.push(`Restoring from pre-migration backup: ${latestBackup}`);
    await restoreFromBackup(db, path.join(backupDir, latestBackup));
    
    return {
      success: true,
      recoveredFrom: 'backup',
      dataLossEstimateMs: Date.now() - fs.statSync(path.join(backupDir, latestBackup)).mtimeMs,
      details,
    };
  }
  
  // 3. Total loss - create fresh
  details.push('No recovery source found - creating fresh database');
  await initializeFreshDatabase(db);
  
  return {
    success: true,
    recoveredFrom: 'clean',
    dataLossEstimateMs: -1, // Unknown
    details,
  };
}

async function replayAutosaveLog(db: Database.Database, entries: any[]): Promise<void> {
  for (const entry of entries) {
    const operations = JSON.parse(entry.operations);
    const tx = db.transaction(() => {
      for (const op of operations) {
        executeOperation(db, op);
      }
      db.prepare('UPDATE autosave_log SET committed = 1 WHERE id = ?').run(entry.id);
    });
    tx();
  }
}

async function estimateDataLoss(db: Database.Database): Promise<number> {
  // Find oldest uncommitted autosave_log entry
  const oldest = db.prepare(`
    SELECT client_ts FROM autosave_log 
    WHERE committed = 0 
    ORDER BY client_ts ASC 
    LIMIT 1
  `).get();
  
  if (!oldest) return 0;
  
  return Date.now() - oldest.client_ts;
}
```

### 2. Snapshot System (WS-4)

```typescript
// main/snapshot-service.ts
interface Snapshot {
  id: string;
  boardId: string;
  name: string | null;
  data: BoardSnapshotData;
  dataHash: string;
  size: number;
  createdAt: number;
  isAuto: boolean;
}

interface BoardSnapshotData {
  board: Board;
  items: Item[];
  connectors: Connector[];
  records: Record[];
  kanbanConfig: KanbanConfig;
}

class SnapshotService {
  private readonly MAX_AUTO_SNAPSHOTS = 100;
  private readonly AUTO_SNAPSHOT_INTERVAL_MS = 5 * 60 * 1000; // 5 minutes
  private readonly AUTO_SNAPSHOT_EDIT_THRESHOLD = 50;
  
  private editCounts = new Map<string, number>();
  private timers = new Map<string, NodeJS.Timeout>();
  
  async createAutoSnapshot(boardId: string): Promise<Snapshot | null> {
    // Check threshold
    const edits = this.editCounts.get(boardId) || 0;
    if (edits < this.AUTO_SNAPSHOT_EDIT_THRESHOLD) return null;
    
    const board = await this.getBoardWithAllData(boardId);
    if (!board) return null;
    
    const data = this.serializeBoard(board);
    const dataHash = await hashData(data);
    
    // Deduplicate: don't create if same as last snapshot
    const lastSnapshot = await this.getLatestSnapshot(boardId);
    if (lastSnapshot && lastSnapshot.dataHash === dataHash) {
      return null;
    }
    
    const snapshot: Snapshot = {
      id: uuid(),
      boardId,
      name: null,
      data,
      dataHash,
      size: JSON.stringify(data).length,
      createdAt: Date.now(),
      isAuto: true,
    };
    
    await this.saveSnapshot(snapshot);
    this.editCounts.set(boardId, 0);
    
    // Purge old auto snapshots
    await this.purgeOldAutoSnapshots(boardId);
    
    return snapshot;
  }
  
  async createNamedSnapshot(boardId: string, name: string): Promise<Snapshot> {
    const board = await this.getBoardWithAllData(boardId);
    const data = this.serializeBoard(board);
    const dataHash = await hashData(data);
    
    const snapshot: Snapshot = {
      id: uuid(),
      boardId,
      name,
      data,
      dataHash,
      size: JSON.stringify(data).length,
      createdAt: Date.now(),
      isAuto: false,
    };
    
    await this.saveSnapshot(snapshot);
    return snapshot;
  }
  
  async restoreSnapshot(snapshotId: string): Promise<Board> {
    const snapshot = await this.getSnapshot(snapshotId);
    if (!snapshot) throw new Error('Snapshot not found');
    
    // Verify integrity
    const currentHash = await hashData(snapshot.data);
    if (currentHash !== snapshot.dataHash) {
      throw new Error('Snapshot data corrupted');
    }
    
    // Restore in transaction
    const db = getDatabase();
    const tx = db.transaction(() => {
      // Delete current board data
      db.prepare('DELETE FROM items WHERE board_id = ?').run(snapshot.boardId);
      db.prepare('DELETE FROM connectors WHERE board_id = ?').run(snapshot.boardId);
      db.prepare('DELETE FROM records WHERE board_id = ?').run(snapshot.boardId);
      
      // Insert snapshot data
      this.insertBoard(snapshot.data.board);
      for (const item of snapshot.data.items) this.insertItem(item);
      for (const conn of snapshot.data.connectors) this.insertConnector(conn);
      for (const record of snapshot.data.records) this.insertRecord(record);
      if (snapshot.data.kanbanConfig) this.updateKanbanConfig(snapshot.data.kanbanConfig);
      
      // Update board timestamp
      db.prepare('UPDATE boards SET updated_at = ?, version = version + 1 WHERE id = ?')
        .run(Date.now(), snapshot.boardId);
    });
    
    tx();
    
    return await this.getBoard(snapshot.boardId);
  }
  
  private async purgeOldAutoSnapshots(boardId: string): Promise<void> {
    const autoSnapshots = db.prepare(`
      SELECT id FROM snapshots 
      WHERE board_id = ? AND is_auto = 1 
      ORDER BY created_at DESC
    `).all(boardId);
    
    if (autoSnapshots.length > this.MAX_AUTO_SNAPSHOTS) {
      const toDelete = autoSnapshots.slice(this.MAX_AUTO_SNAPSHOTS);
      const ids = toDelete.map(s => s.id);
      db.prepare(`DELETE FROM snapshots WHERE id IN (${ids.map(() => '?').join(',')})`).run(...ids);
    }
  }
  
  registerEdit(boardId: string): void {
    const count = (this.editCounts.get(boardId) || 0) + 1;
    this.editCounts.set(boardId, count);
    
    // Debounced auto-snapshot check
    if (count >= this.AUTO_SNAPSHOT_EDIT_THRESHOLD) {
      const timer = this.timers.get(boardId);
      if (timer) clearTimeout(timer);
      this.timers.set(boardId, setTimeout(() => this.createAutoSnapshot(boardId), 1000));
    }
  }
}

export const snapshotService = new SnapshotService();
```

### 3. Pre-Migration Backup

```typescript
// main/migration-backup.ts
import * as fs from 'fs';
import * as path from 'path';
import { app } from 'electron';

const BACKUP_DIR = path.join(app.getPath('userData'), 'backups');
const MAX_BACKUPS = 5;

async function createPreMigrationBackup(fromVersion: number): Promise<string> {
  if (!fs.existsSync(BACKUP_DIR)) {
    fs.mkdirSync(BACKUP_DIR, { recursive: true });
  }
  
  const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
  const backupName = `pre-migration-v${fromVersion}-${timestamp}.db`;
  const backupPath = path.join(BACKUP_DIR, backupName);
  
  const db = getDatabase();
  
  // Use SQLite backup API (online, non-blocking)
  await new Promise<void>((resolve, reject) => {
    const backup = db.backup(backupPath);
    backup.step(-1, (err) => {
      if (err) reject(err);
      else resolve();
    });
  });
  
  // Verify backup integrity
  const backupDb = new Database(backupPath, { readonly: true });
  const integrity = backupDb.pragma('integrity_check');
  backupDb.close();
  
  if (integrity !== 'ok') {
    fs.unlinkSync(backupPath);
    throw new Error(`Backup integrity check failed: ${integrity}`);
  }
  
  // Prune old backups
  pruneOldBackups();
  
  return backupPath;
}

function pruneOldBackups(): void {
  const backups = fs.readdirSync(BACKUP_DIR)
    .filter(f => f.startsWith('pre-migration-') && f.endsWith('.db'))
    .map(f => ({
      name: f,
      path: path.join(BACKUP_DIR, f),
      mtime: fs.statSync(path.join(BACKUP_DIR, f)).mtimeMs,
    }))
    .sort((a, b) => b.mtime - a.mtime);
  
  if (backups.length > MAX_BACKUPS) {
    for (const backup of backups.slice(MAX_BACKUPS)) {
      fs.unlinkSync(backup.path);
    }
  }
}
```

---

## Chaos Testing Suite

### Test 1: Kill During Continuous Editing

```typescript
// tests/m0/chaos-crash-during-edit.test.ts
import { describe, it, expect, beforeEach, afterEach } from 'vitest';
import { spawn, ChildProcess } from 'child_process';
import Database from 'better-sqlite3';
import * as fs from 'fs';
import * as path from 'path';

const TEST_DB = path.join(__dirname, 'chaos-edit.db');
const APP = path.join(__dirname, '../../dist/main/index.js');

describe('Chaos: Crash During Continuous Editing', () => {
  let child: ChildProcess;
  let db: Database.Database;
  
  beforeEach(async () => {
    cleanupTestDb();
    child = spawnApp();
    await waitForReady(child);
    db = new Database(TEST_DB);
  });
  
  afterEach(() => {
    child.kill('SIGKILL');
    db.close();
  });
  
  it('should lose ≤2s of edits when killed during rapid typing', async () => {
    const boardId = await invoke(child, 'board:create', { title: 'Chaos Test' });
    const totalEdits = 500;
    const editsPerSecond = 50;
    const interval = 1000 / editsPerSecond;
    
    const startTime = Date.now();
    const editTimes: number[] = [];
    
    // Rapid edits
    for (let i = 0; i < totalEdits; i++) {
      const editStart = Date.now();
      await invoke(child, 'item:create', {
        boardId,
        type: 'sticky',
        x: (i % 50) * 100,
        y: Math.floor(i / 50) * 100,
        content: { text: `Edit ${i} at ${Date.now()}` }
      });
      editTimes.push(Date.now());
      
      if (i % editsPerSecond === 0) await wait(interval);
    }
    
    const totalDuration = Date.now() - startTime;
    console.log(`${totalEdits} edits in ${totalDuration}ms (${(totalEdits/totalDuration*1000).toFixed(0)}/sec)`);
    
    // CRASH - Hard kill
    const killTime = Date.now();
    child.kill('SIGKILL');
    await waitForExit(child);
    
    // Verify recovery
    const recoveredDb = new Database(TEST_DB);
    const integrity = recoveredDb.pragma('integrity_check');
    expect(integrity).toBe('ok');
    
    const items = recoveredDb.prepare('SELECT * FROM items WHERE board_id = ? ORDER BY created_at').all(boardId);
    const recoveredCount = items.length;
    
    // Calculate data loss
    const lastRecoveredEdit = items.length > 0 
      ? items[items.length - 1].created_at 
      : startTime;
    const dataLossMs = killTime - lastRecoveredEdit;
    
    console.log(`Recovered ${recoveredCount}/${totalEdits} edits`);
    console.log(`Data loss: ${dataLossMs}ms`);
    
    // PRD: ≤2 seconds data loss
    expect(dataLossMs).toBeLessThanOrEqual(2000);
    
    // At least 90% recovered (allowing for in-flight batch)
    expect(recoveredCount).toBeGreaterThanOrEqual(totalEdits * 0.9);
    
    recoveredDb.close();
  });
});
```

### Test 2: Kill During Connector Routing

```typescript
it('should maintain connector integrity when killed during routing', async () => {
  const boardId = await invoke(child, 'board:create', { title: 'Connector Chaos' });
  
  // Create 20 items in a grid
  const itemIds: string[] = [];
  for (let row = 0; row < 4; row++) {
    for (let col = 0; col < 5; col++) {
      const id = await invoke(child, 'item:create', {
        boardId, type: 'shape', x: col * 200, y: row * 150,
        content: { shapeKind: 'rect' }
      });
      itemIds.push(id);
    }
  }
  
  // Create connectors between all adjacent items
  const connectorIds: string[] = [];
  for (let i = 0; i < itemIds.length - 1; i++) {
    const id = await invoke(child, 'connector:create', {
      boardId,
      sourceItemId: itemIds[i],
      targetItemId: itemIds[i + 1],
      pathType: 'elbow'
    });
    connectorIds.push(id);
  }
  
  // Rapidly move items (triggers connector recalculation)
  const movePromises: Promise<any>[] = [];
  for (let i = 0; i < 100; i++) {
    const itemId = itemIds[i % itemIds.length];
    movePromises.push(invoke(child, 'item:update', {
      id: itemId,
      boardId,
      changes: { x: Math.random() * 1000, y: Math.random() * 800 }
    }));
  }
  
  // Don't await - kill during moves
  await wait(50);
  child.kill('SIGKILL');
  await waitForExit(child);
  
  // Verify
  const recoveredDb = new Database(TEST_DB);
  expect(recoveredDb.pragma('integrity_check')).toBe('ok');
  
  // All items should exist
  const items = recoveredDb.prepare('SELECT COUNT(*) as c FROM items WHERE board_id = ?').get(boardId);
  expect(items.c).toBe(itemIds.length);
  
  // All connectors should exist and be valid
  const connectors = recoveredDb.prepare('SELECT * FROM connectors WHERE board_id = ?').all(boardId);
  expect(connectors.length).toBe(connectorIds.length);
  
  for (const conn of connectors) {
    // Verify source and target still exist
    const source = recoveredDb.prepare('SELECT 1 FROM items WHERE id = ?').get(conn.source_item_id);
    const target = recoveredDb.prepare('SELECT 1 FROM items WHERE id = ?').get(conn.target_item_id);
    expect(source).toBeTruthy();
    expect(target).toBeTruthy();
  }
  
  recoveredDb.close();
});
```

### Test 3: Power Loss Simulation

```typescript
it('should survive simulated power loss (sync + kill)', async () => {
  const boardId = await invoke(child, 'board:create', { title: 'Power Loss' });
  
  // Write a batch
  for (let i = 0; i < 100; i++) {
    await invoke(child, 'item:create', {
      boardId, type: 'sticky', x: i * 10, y: i * 10,
      content: { text: `Power test ${i}` }
    });
  }
  
  // Force OS sync (simulate flush to disk)
  await invoke(child, 'test:forceSync'); // Custom IPC to call fs.sync()
  
  // Immediate kill
  child.kill('SIGKILL');
  await waitForExit(child);
  
  // Verify
  const recoveredDb = new Database(TEST_DB);
  expect(recoveredDb.pragma('integrity_check')).toBe('ok');
  
  const items = recoveredDb.prepare('SELECT COUNT(*) as c FROM items WHERE board_id = ?').get(boardId);
  expect(items.c).toBe(100); // All should survive sync
  
  recoveredDb.close();
});
```

### Test 4: Corruption Recovery

```typescript
it('should recover from snapshot when DB corrupted', async () => {
  const boardId = await invoke(child, 'board:create', { title: 'Corruption Test' });
  
  // Create some data
  for (let i = 0; i < 20; i++) {
    await invoke(child, 'item:create', {
      boardId, type: 'sticky', x: i * 50, y: 0,
      content: { text: `Item ${i}` }
    });
  }
  
  // Create named snapshot
  await invoke(child, 'snapshot:create', { boardId, name: 'Before Corruption' });
  
  // Add more data
  for (let i = 20; i < 40; i++) {
    await invoke(child, 'item:create', {
      boardId, type: 'sticky', x: i * 50, y: 100,
      content: { text: `Item ${i}` }
    });
  }
  
  // Kill cleanly
  await invoke(child, 'app:quit');
  await waitForExit(child);
  
  // CORRUPT THE DATABASE
  const db = new Database(TEST_DB);
  db.exec('PRAGMA writable_schema = ON; DELETE FROM sqlite_master WHERE type = "table";');
  db.close();
  
  // Restart app
  child = spawnApp();
  await waitForReady(child);
  
  // App should detect corruption and restore from snapshot
  const recoveredDb = new Database(TEST_DB);
  expect(recoveredDb.pragma('integrity_check')).toBe('ok');
  
  // Should have at least the 20 items from snapshot
  const items = recoveredDb.prepare('SELECT COUNT(*) as c FROM items WHERE board_id = ?').get(boardId);
  expect(items.c).toBeGreaterThanOrEqual(20);
  
  recoveredDb.close();
  child.kill();
});
```

### Test 5: Concurrent Operations

```typescript
it('should handle multiple boards with simultaneous edits', async () => {
  // Create 5 boards
  const boardIds = await Promise.all(
    Array.from({ length: 5 }, (_, i) => invoke(child, 'board:create', { title: `Board ${i}` }))
  );
  
  // Simultaneous edits on all boards
  const editPromises: Promise<any>[] = [];
  for (const boardId of boardIds) {
    for (let i = 0; i < 50; i++) {
      editPromises.push(invoke(child, 'item:create', {
        boardId, type: 'sticky', x: i * 20, y: i * 20,
        content: { text: `Concurrent ${i}` }
      }));
    }
  }
  
  // Kill mid-flight
  await wait(30);
  child.kill('SIGKILL');
  await waitForExit(child);
  
  // Verify all boards
  const recoveredDb = new Database(TEST_DB);
  expect(recoveredDb.pragma('integrity_check')).toBe('ok');
  
  for (const boardId of boardIds) {
    const items = recoveredDb.prepare('SELECT COUNT(*) as c FROM items WHERE board_id = ?').get(boardId);
    expect(items.c).toBeGreaterThan(0);
  }
  
  recoveredDb.close();
});
```

---

## Test Matrix

| Test | Scenario | Kill Point | Expected Recovery |
|---|---|---|---|
| Rapid typing | 50 edits/sec for 10s | Random | ≤2s loss, DB intact |
| Connector moves | 100 moves in 50ms | During routing | All connectors valid |
| Power loss | 100 writes + fsync | Post-sync | 0 loss |
| Snapshot restore | Corrupt DB file | After corruption | ≥ snapshot data |
| Concurrent boards | 5 boards × 50 edits | Random | All boards valid |
| Large batch | 1000 ops in transaction | Mid-transaction | Atomic (all/none) |
| WAL growth | 10MB WAL + kill | Random | Auto-replay |
| Shutdown flush | App quit with pending | Before flush | All flushed |

---

## Success Criteria

- [ ] All chaos tests pass
- [ ] Data loss ≤2s in all crash scenarios
- [ ] Database integrity always "ok" after recovery
- [ ] Connector validity 100% maintained
- [ ] Snapshot restore recovers ≥ snapshot point
- [ ] No data corruption in any test
- [ ] Recovery time <5s for 5k object board
- [ ] No memory leaks during extended chaos runs

---

## Metrics to Capture

| Metric | Target |
|---|---|
| Avg data loss (typing) | < 500ms |
| Max data loss (any test) | ≤ 2000ms |
| Recovery time (5k board) | < 5s |
| DB integrity checks | 100% "ok" |
| Connector validity | 100% |
| Snapshot restore completeness | ≥ 100% of snapshot |

---

## Timeline

| Week | Deliverable |
|---|---|
| 1 | Recovery startup sequence, snapshot service |
| 2 | Chaos test infrastructure, basic kill tests |
| 3 | Advanced chaos (connectors, power loss, corruption) |
| 4 | Full test suite, metrics collection, report |

---

## Output

Report: `m0-crash-recovery-report.md` with:
- Test results table (all scenarios)
- Data loss measurements (histogram)
- Recovery time measurements
- Integrity check results
- Screenshots of DB state pre/post
- Go/No-go for production crash safety