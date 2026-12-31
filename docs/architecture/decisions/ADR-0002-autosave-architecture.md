# ADR-0002: Autosave Architecture

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires: "Autosave within 2 seconds of any change" (WS-2) and "No work lost beyond last 2 seconds after crash" (NF-9, G3).

## Decision

**SQLite WAL mode + synchronous=FULL + debounced batch writer in Main process + snapshot recovery**.

### Architecture

```
Renderer (edits) 
    │ 500ms debounce, batch operations
    ▼
IPC: autosave:batch (typed, validated)
    │
    ▼
Main Process (single writer queue)
    │ BEGIN IMMEDIATE transaction
    │ Execute batched operations
    │ COMMIT (durable at fsync)
    ▼
SQLite (WAL + FULL)
    │ wal_autocheckpoint=1000
    ▼
Background checkpoint
```

### Key Parameters

| Parameter | Value | Rationale |
|---|---|---|
| Debounce | 500ms | Balances latency vs batching |
| Max batch age | 2s | Meets PRD target |
| Synchronous | FULL | Durability on power loss |
| Journal mode | WAL | Concurrent readers |
| Checkpoint | 1000 pages | Prevent WAL growth |
| Snapshots | 50 edits or 5min | Recovery points |

## Consequences

### Positive
- Meets 2s durability target
- Crash-safe: WAL replay on restart
- No UI blocking (async IPC)
- Snapshots provide defense-in-depth

### Negative
- IPC serialization overhead (mitigated by batching)
- Main process becomes write bottleneck (single writer, acceptable for single-user)
- WAL file growth if checkpoint lags (auto-checkpoint + manual on idle)

## Verification

M0 Chaos Test:
- Kill process during continuous editing (100 edits/sec)
- Verify ≤2s data loss on restart
- Verify DB integrity (PRAGMA integrity_check)

---

## Related Requirements

- WS-2 (Autosave)
- NF-9 (Crash Safety)
- G3 (Crash Safety Goal)