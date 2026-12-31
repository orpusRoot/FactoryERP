# ADR-0005: Undo/Redo Command Pattern

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires: "Undo and redo of at least 200 steps per session" (CV-3).

## Decision

**Command Pattern with delta compression + selective serialization**.

### Architecture

```typescript
interface Command {
  id: UUID;
  type: string;           // 'moveItem', 'updateStyle', 'createConnector', etc.
  timestamp: number;
  boardId: UUID;
  // Minimal data to execute + undo
  execute: (state: AppState) => void;
  undo: (state: AppState) => void;
  // For serialization (persistence, debugging)
  serialize(): CommandData;
  static deserialize(data: CommandData): Command;
}

// Delta compression: store only changed fields
interface MoveItemCommand extends Command {
  type: 'moveItem';
  itemId: UUID;
  previousX: number;
  previousY: number;
  nextX: number;
  nextY: number;
}
```

### Command Manager

```typescript
class CommandManager {
  private past: Command[] = [];    // Undo stack (max 200)
  private future: Command[] = [];  // Redo stack
  private readonly MAX_STEPS = 200;

  execute(command: Command): void {
    command.execute(this.appState);
    this.past.push(command);
    if (this.past.length > this.MAX_STEPS) {
      this.past.shift(); // Drop oldest
    }
    this.future = []; // Clear redo on new action
  }

  undo(): void {
    const cmd = this.past.pop();
    if (cmd) {
      cmd.undo(this.appState);
      this.future.push(cmd);
    }
  }

  redo(): void {
    const cmd = this.future.pop();
    if (cmd) {
      cmd.execute(this.appState);
      this.past.push(cmd);
    }
  }
}
```

### Micro-Operation Grouping

| User Action | Commands Generated | Grouped As |
|---|---|---|
| Drag item | Many `moveItem` (per frame) | Single `dragItem` (start→end) |
| Type in sticky | Many `updateContent` | Single `editSticky` (debounced 300ms) |
| Draw stroke | Many `addPoint` | Single `drawStroke` (on pointer up) |
| Connector create | `createConnector` | Single |

## Consequences

### Positive
- Predictable 200-step limit
- Grouped commands = semantic undo (not per-frame)
- Serialization enables persistence across sessions (P2)
- Testable: each command unit-testable

### Negative
- Memory for 200 commands × large board (mitigated: delta only, max payload ~1KB)
- Command implementation per operation type (boilerplate)

## Verification

- Unit: each command execute/undo roundtrip
- Integration: 200 random commands → state matches
- Performance: undo/redo <100ms at 5k objects

---

## Related Requirements

- CV-3 (Undo/Redo)
- NF-4 (Memory - undo stack)