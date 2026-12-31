# ADR-0007: Shared Record Synchronization (PL-5)

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires: "Kanban, table and timeline are views of the same records: one edit updates all" (PL-5).

## Decision

**Single source of truth (PlanningStore) + derived reactive views + optimistic UI + background persistence**.

### Architecture

```
┌─────────────────────────────────────────────┐
│            PlanningStore (Single Source)    │
│  - Map<RecordId, Record>                    │
│  - Reactive (signals/observables)           │
│  - Validation (status, dependencies)        │
└────────────┬────────────────────────────────┘
             │
     ┌───────┼───────┐
     ▼       ▼       ▼
  Kanban   Table   Timeline
  View     View    View
  (derived)         (derived)
```

### Sync Flow

1. **User edits in any view** → View calls `planningStore.updateRecord(id, fields)`
2. **Store validates** → Checks status values, dependency cycles, field types
3. **Store updates** → Mutates record, increments version, notifies subscribers
4. **Views react** → Derived computations re-run (memoized)
5. **Background persist** → Debounced IPC to Main → SQLite (same as autosave)

### Conflict Resolution

| Scenario | Resolution |
|---|---|
| Two views edit same field | Last-write-wins (optimistic) + toast "Updated from another view" |
| Circular dependency | Reject at validation, show error toast |
| Status value not in Kanban columns | Auto-add column or reject (configurable) |

### Data Model Alignment

- Kanban columns = distinct `status` values in records
- Table columns = `RecordFields` keys (typed)
- Timeline bars = `startDate` + `dueDate` (or `estimate`)
- Dependencies = `dependencies: UUID[]` in record

## Consequences

### Positive
- True single source of truth
- Zero manual sync code
- Views stay consistent by construction
- Easy to add new views (Calendar, Gantt, etc.)

### Negative
- Store becomes central coupling point
- Validation must be comprehensive
- Derived view computations must be memoized for performance

## Verification

R3 Integration Test:
- Edit record in Kanban → verify Table + Timeline update <16ms
- Edit in Table → verify Kanban column move
- Edit in Timeline → verify dates in Table
- 1000 concurrent edits across views → 0 divergences

---

## Related Requirements

- PL-1, PL-2, PL-3, PL-4, PL-5
- NF-2 (Canvas Performance - planning views on canvas)