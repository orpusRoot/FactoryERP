# Requirements Specification — OnePillar

Version: 1.0
Date: 2026-12-31
Source: PRD v1.0 + Product Discovery Analysis

---

## Requirement Format

Each requirement has a unique ID preserving PRD numbering:
- **WS** — Workspace & Files
- **CV** — Canvas & Editing
- **OB** — Objects & Brainstorming
- **DG** — Diagrams & Mind Maps
- **PL** — Planning
- **DS** — Documents, Study & Presentation
- **NF** — Non-Functional (added)

Priority: **P0** (blocks release), **P1** (ships unless quality threatened), **P2** (optional)

---

## WS — Workspace & Files

### WS-1 Dashboard (P0)
**Title**: Board dashboard with management operations
**Description**: Dashboard displays all boards with create, rename, duplicate, delete, folders, tags, favorites, and thumbnails.
**Acceptance Criteria**:
- Create new board from dashboard
- Rename board inline
- Duplicate board (deep copy including assets)
- Delete board → moves to Trash
- Organize boards into folders
- Tag boards with multiple tags
- Mark/unmark favorites
- Display board thumbnails (generated from canvas)
- Filter by folder, tag, favorite
- Sort by name, created, updated
**Dependencies**: WS-3 (Trash), WS-4 (Version history for duplicate)

### WS-2 Autosave (P0)
**Title**: Automatic persistence within 2 seconds
**Description**: Any change to board data is durably persisted to SQLite within 2 seconds of the change occurring.
**Acceptance Criteria**:
- Edit timestamp recorded
- Database transaction committed ≤ 2s after last edit in a burst
- No data loss beyond 2s window on crash/kill
- Works during continuous rapid editing
- No UI blocking during autosave
**Dependencies**: Database schema, IPC bridge, Main process persistence

### WS-3 Trash (P0)
**Title**: Deleted boards recoverable for 30 days
**Description**: Deleted boards move to Trash with 30-day retention and restore capability.
**Acceptance Criteria**:
- Delete from dashboard → board in Trash
- Trash shows board name, original folder, deletion date
- Restore returns board to original location
- Auto-purge after 30 days (configurable)
- Manual permanent delete available
- Trash accessible from dashboard
**Dependencies**: WS-1, WS-4 (snapshots preserved)

### WS-4 Version History (P0)
**Title**: Automatic snapshots and named versions with restore
**Description**: Board state captured automatically and on demand; user can restore any version.
**Acceptance Criteria**:
- Auto-snapshot on significant changes (configurable interval/threshold)
- Named versions created by user
- Version list shows timestamp, name, preview thumbnail
- Restore replaces current board state (with confirmation)
- Current state preserved as implicit version before restore
- Storage efficient (delta or full based on size)
**Dependencies**: WS-2, Snapshot entity, Storage capacity

### WS-5 Board Portability (P0)
**Title**: Export/import board as single `.lboard` file
**Description**: Complete board including all objects, connectors, records, assets, and metadata exports as one file.
**Acceptance Criteria**:
- Export produces single `.lboard` file
- File contains: board metadata, all items, connectors, records, assets (embedded or referenced), snapshots (optional)
- Import on clean install recreates identical board
- Assets preserved (images, PDFs, attachments)
- Version compatibility marked in file
- Import validates file integrity (checksum)
- Large boards (>1GB) handled via streaming
**Dependencies**: All entities, Asset storage, Serialization format

### WS-6 Export Formats (P0)
**Title**: Export selection/frame/board to PNG, SVG, PDF
**Description**: Visual export of canvas content to standard formats.
**Acceptance Criteria**:
- Export current selection, specific frame, or entire board
- PNG: raster at configurable DPI (72, 150, 300)
- SVG: vector output preserving shapes, text, connectors
- PDF: multi-page for frames, single page for board/selection; text selectable; Arabic RTL correct
- Export respects visible layers, locked/hidden objects
- Background: transparent (PNG/SVG) or canvas color (PDF)
**Dependencies**: CV-6 (Arabic), Rendering engine, Font embedding

### WS-7 Full-Text Search (P1)
**Title**: Search across all boards, Arabic and English
**Description**: Global search finding content in sticky notes, documents, shapes, records, tags.
**Acceptance Criteria**:
- Search input on dashboard and in board
- Results grouped by board with preview snippet
- Arabic and English both searched (stemming/normalization)
- Filters: board, type, date range, tags
- Keyboard navigation of results
- Open result navigates to object/board
- Index updated within 2s of edit (sync with autosave)
**Dependencies**: SQLite FTS5, Arabic tokenizer, WS-2

### WS-8 Scheduled Backup (P1)
**Title**: Automated backup to user-chosen folder
**Description**: Periodic full backup of workspace to external location.
**Acceptance Criteria**:
- User configures backup folder path
- Schedule: daily, weekly, or manual
- Backup includes all boards, assets, settings
- Incremental backup (changed files only)
- Backup integrity verification
- Restore from backup wizard
- Notification on success/failure
**Dependencies**: WS-5, File system access, Scheduler

---

## CV — Canvas & Editing

### CV-1 Viewport Control (P0)
**Title**: Zoom, pan, minimap navigation
**Description**: Full viewport manipulation for infinite canvas.
**Acceptance Criteria**:
- Zoom range: 5% – 400%
- Pan: mouse drag (Space+drag), touch, scroll wheel (vertical/horizontal)
- Zoom to fit (all objects), zoom to selection
- Minimap: shows full board, viewport indicator, click to navigate
- Zoom controls: buttons, slider, keyboard (+/-), mouse wheel + Ctrl
- Smooth animated transitions (configurable)
- Current zoom level displayed
**Dependencies**: React Flow viewport, Canvas coordinate system

### CV-2 Object Manipulation (P0)
**Title**: Multi-select, transform, align, snap, grid
**Description**: Standard canvas object operations.
**Acceptance Criteria**:
- Multi-select: marquee (drag), Shift+click, Ctrl+A (all on viewport)
- Move: drag, arrow keys (1px), Shift+arrow (10px)
- Resize: handles, maintain aspect (Shift), from center (Alt)
- Rotate: handle, 15° snap (Shift), numeric input
- Align: left, center, right, top, middle, bottom
- Distribute: horizontal, vertical spacing
- Snap to grid (configurable size, on/off)
- Snap to objects (edges, centers)
- Grid overlay toggle
**Dependencies**: CV-1, React Flow node interactions, Geometry utilities

### CV-3 Undo/Redo (P0)
**Title**: Minimum 200 steps per session
**Description**: Command-pattern history for all user actions.
**Acceptance Criteria**:
- Undo (Ctrl+Z), Redo (Ctrl+Y / Ctrl+Shift+Z)
- Minimum 200 steps retained
- Groups related micro-operations (e.g., drag = one step)
- History persists across board switches in session
- Clear history on new board create/open
- Keyboard shortcuts work globally
- Menu shows recent actions for selective undo (optional)
**Dependencies**: Command infrastructure, State management

### CV-4 Copy/Paste (P0)
**Title**: Clipboard operations within and between boards, OS integration
**Description**: Copy objects to clipboard; paste into same or different board; accept OS clipboard content.
**Acceptance Criteria**:
- Copy selected objects (Ctrl+C)
- Paste at cursor/canvas center (Ctrl+V)
- Paste offset for repeated pastes
- Copy/paste between board tabs/windows
- Accept images from OS clipboard (PNG, JPEG)
- Accept text from OS clipboard (plain, rich)
- Paste text → creates sticky notes (one per paragraph) or text blocks
- Custom MIME type for full fidelity cross-board paste
- Duplicate (Ctrl+D) as copy+paste in place
**Dependencies**: CV-2, Electron clipboard API, Serialization format

### CV-5 Object Organization (P0)
**Title**: Group, lock, z-order
**Description**: Structural object management.
**Acceptance Criteria**:
- Group: multiple objects → single group object (Ctrl+G)
- Ungroup: restore children (Ctrl+Shift+G)
- Lock: prevent selection/movement (context menu, shortcut)
- Unlock: from layers panel or context menu
- Bring forward, send backward, bring to front, send to back
- Layers panel shows hierarchy, lock/visibility toggles
- Groups can be nested
- Locked objects excluded from marquee select
**Dependencies**: CV-2, Item hierarchy (parentId), Z-index management

### CV-6 Arabic RTL Support (P0)
**Title**: Correct RTL rendering and editing for Arabic and mixed text
**Description**: Full bidirectional text support in all text-bearing objects.
**Acceptance Criteria**:
- Arabic text renders correctly (shaping, ligatures, diacritics)
- Mixed Arabic/English: logical order preserved, visual order correct
- Cursor movement logical (not visual)
- Selection highlights logical range
- Punctuation, numbers, parentheses positioned correctly per UAX #9
- RTL/LTR paragraph direction detected or user-set
- Works in: sticky notes, text blocks, documents, table cells, shape labels, connector labels
- Export (PNG, SVG, PDF) preserves correct visual order
- Font fallback for Arabic glyphs
**Dependencies**: Font bundling, Text shaping engine (HarfBuzz via Canvas/SVG), Tiptap RTL, PDF.js RTL

### CV-7 Themes (P1)
**Title**: Light and dark themes
**Description**: Application-wide theme switching.
**Acceptance Criteria**:
- Light theme (default)
- Dark theme
- System preference detection (Windows setting)
- Manual override in settings
- Theme applies to: chrome, panels, dialogs, menus, canvas UI
- Canvas object colors independent of theme (user colors preserved)
- Theme change instant (no restart)
- Custom accent color (P2)
**Dependencies**: Design tokens, CSS variables, React Context

### CV-8 Command Palette (P1)
**Title**: Command palette and configurable shortcuts
**Description**: Searchable command interface + keyboard customization.
**Acceptance Criteria**:
- Open with Ctrl+K (configurable)
- Fuzzy search all commands
- Show shortcut next to command
- Execute on Enter
- Recent/frequent commands prioritized
- Shortcut editor in settings: view, add, remove, reset
- Conflict detection
- Shortcuts persist per user
**Dependencies**: Command registry, Settings storage, Keyboard event handling

---

## OB — Objects & Brainstorming

### OB-1 Sticky Notes (P0)
**Title**: Colored sticky notes with auto-fit and Tab creation
**Description**: Primary brainstorming object.
**Acceptance Criteria**:
- Create: N key, toolbar, context menu
- Colors: 8+ preset colors, custom color picker
- Auto-fit: width expands to content, max width configurable; height fits text
- Text: plain, multi-line, basic formatting (bold, italic via shortcuts)
- Tab key at end of note → creates new note to right (or down)
- Drag from edge → connector (if DG-1)
- Resize handle overrides auto-fit temporarily
- Duplicate: Ctrl+D
- Delete: Del/Backspace
**Dependencies**: CV-2, CV-4, CV-6, React Flow node type

### OB-2 Shapes, Text, Pen, Highlighter, Eraser (P0)
**Title**: Basic drawing and annotation tools
**Description**: Vector shapes, free text, freehand ink.
**Acceptance Criteria**:
- **Shapes**: Rectangle, rounded rect, ellipse, diamond, triangle, arrow, line; stroke/fill color, stroke width, dash style
- **Text blocks**: Multi-line, formatting, auto-width or fixed
- **Pen**: Pressure-sensitive (Windows Ink), variable stroke width, color, opacity; perfect-freehand smoothing
- **Highlighter**: Semi-transparent, straight or freehand, behind objects
- **Eraser**: Stroke eraser (removes entire stroke), area eraser
- Tool switching: V/H/N/S/T/P/L/F + custom
- Pen/strokes as distinct object type (not SVG paths per point)
**Dependencies**: perfect-freehand, React Flow custom nodes, Windows Pointer Events

### OB-3 Frames (P0)
**Title**: Frames with titles, order list, navigation
**Description**: Container objects for organization and presentation.
**Acceptance Criteria**:
- Create frame around selection or empty
- Frame title (editable, visible on frame border)
- Frame content moves with frame
- Frame order list (left panel): reorder, rename, navigate
- Click frame in list → zoom to frame
- Frames nestable
- Frame background color/opacity
- Export frame as slide (DS-5)
- Delete frame: option to delete contents or ungroup
**Dependencies**: CV-2, CV-5, Item hierarchy, DS-5

### OB-4 Bulk Paste (P1)
**Title**: Lines → sticky notes
**Description**: Paste multi-line text; each line becomes a sticky note.
**Acceptance Criteria**:
- Paste text with newlines
- Each non-empty line → one sticky note
- Notes arranged in grid or column
- Preserve line order
- Works from OS clipboard and internal copy
**Dependencies**: OB-1, CV-4

### OB-5 Clustering & Voting (P1)
**Title**: Cluster by color/tag; dot voting with ranked results; timer
**Description**: Brainstorming facilitation tools.
**Acceptance Criteria**:
- **Cluster**: Select notes → group by color or tag → auto-arrange
- **Dot voting**: Each note gets vote count; click to add/remove vote; user has limited votes (configurable)
- **Ranked results**: Sort by votes; show rank badges
- **Timer**: Visible countdown; start/pause/reset; sound/notification at end
- All single-user (no collaboration)
**Dependencies**: OB-1, OB-3, State management

---

## DG — Diagrams & Mind Maps

### DG-1 Connectors (P0)
**Title**: Anchored connectors that follow objects
**Description**: Lines connecting objects at defined anchor points.
**Acceptance Criteria**:
- Types: straight, elbow (orthogonal), curved (bezier)
- Anchors: predefined (top, bottom, left, right, center, corners) + custom
- Connectors bound to source/target item + anchor
- Move/resize either object → connector updates path
- Group move → internal connectors preserved, external update
- Delete object → connector deleted or dangling (configurable)
- Connector selection shows handles for rerouting
**Dependencies**: React Flow edges, Geometry, Anchor system

### DG-2 Connector Styling (P0)
**Title**: Arrowheads, labels, line styles
**Description**: Visual customization of connectors.
**Acceptance Criteria**:
- Arrowheads: none, arrow, circle, diamond, async (open) — source and target independently
- Labels: text on connector, draggable position, background badge
- Line styles: solid, dashed, dotted, double
- Stroke color, width
- Multiple labels per connector (P2)
**Dependencies**: DG-1, React Flow edge styling

### DG-3 Diagram Libraries (P0)
**Title**: Flowchart, UML, ERD, BPMN shape libraries with search
**Description**: Predefined shape palettes for diagram types.
**Acceptance Criteria**:
- **Flowchart**: Terminator, process, decision, data, document, predefined process, etc.
- **UML**: Class, interface, actor, use case, component, node, package, etc.
- **ERD**: Entity, attribute, relationship, weak entity, etc.
- **BPMN**: Task, event, gateway, pool, lane, data object, etc.
- Each shape: icon, default size, connection anchors, semantic type
- Search/filter in palette by name
- Custom shape library (user-defined) P2
- Drag from palette to canvas
**Dependencies**: OB-2, DG-1, React Flow custom nodes

### DG-4 Mind Maps (P0)
**Title**: Keyboard-driven mind map with auto-layout
**Description**: Radial hierarchy with fast keyboard creation.
**Acceptance Criteria**:
- Central topic → children (Tab/Enter) → siblings (Enter)
- Collapse/expand branches
- Auto-layout: radial or horizontal tree
- Layout recalculates on add/move/delete
- Drag to reparent
- Styles per level (color, shape)
- Export as image/outline
**Dependencies**: DG-1, elkjs layout, Custom node type

### DG-5 Auto-Layout (P1)
**Title**: Tree and layered layout for selection
**Description**: Apply automatic layout to selected diagram elements.
**Acceptance Criteria**:
- Select nodes → apply Tree (hierarchical) or Layered (flow) layout
- Respects existing connectors
- Options: direction, spacing, alignment
- Undoable (CV-3)
- Works on mind maps, flowcharts, UML
**Dependencies**: DG-1, DG-3, elkjs

### DG-6 Mermaid Import (P1)
**Title**: Mermaid text → editable objects (flowcharts); others as images
**Description**: Parse Mermaid syntax into native canvas objects.
**Acceptance Criteria**:
- Paste/import Mermaid text
- Flowchart diagrams → native nodes + connectors (fully editable)
- Sequence, class, state, Gantt, pie, etc. → rendered as SVG image object
- Error reporting for unsupported syntax
- Round-trip: native flowchart → Mermaid export (P2)
**Dependencies**: Mermaid parser, DG-1, DG-3, DG-4

---

## PL — Planning

### PL-1 Cards (P0)
**Title**: Planning records with rich fields
**Description**: Data model backing Kanban, Table, Timeline.
**Acceptance Criteria**:
- Fields: Title (required), Description (rich text), Status, Due date, Tags (multiple), Checklist (items with done), Priority (Low/Med/High/Critical), Assignee (single-user), Story points/Estimate
- Extensible custom fields (P2)
- Card exists independently of views
- Unique ID per card
**Dependencies**: Record entity, DS-1 (rich text)

### PL-2 Kanban (P0)
**Title**: Kanban board with custom columns, drag-drop, WIP limits
**Description**: Column-based view of cards.
**Acceptance Criteria**:
- Columns = status values; user adds/removes/reorders/renames
- Drag cards between columns → updates status
- WIP limit per column (visual indicator, not enforced)
- Card preview: title, tags, priority, due date, checklist progress
- Quick-add card at column bottom
- Filter by tag, assignee, priority
- Swimlanes by tag/assignee (P2)
**Dependencies**: PL-1, PL-5, Drag-drop (React DnD or @dnd-kit)

### PL-3 Table (P0)
**Title**: Tabular view with typed columns, sort, filter, group
**Description**: Spreadsheet-like view of cards.
**Acceptance Criteria**:
- Columns: all card fields + custom; show/hide/reorder
- Typed columns: text, date, select, multi-select, number, checkbox, rich text
- Sort: single/multi-column, ascending/descending
- Filter: per-column, combined; save filter views
- Group by column: collapsible groups with aggregates (count, sum)
- Inline edit: click cell → edit; Enter saves
- Row height: compact/comfortable
- Column resize, reorder, pin
- Export visible columns to CSV
**Dependencies**: PL-1, PL-5, Virtualized table (TanStack Table)

### PL-4 Timeline (P1)
**Title**: Gantt-style timeline with scales and dependencies
**Description**: Time-based view of cards.
**Acceptance Criteria**:
- Scales: day, week, month, quarter (zoom)
- Bars: start date – due date (or estimate)
- Dependencies: link cards (blocks, relates to); show dependency lines
- Drag bar to change dates
- Drag dependency handle to create link
- Critical path highlight (P2)
- Milestones (zero-duration cards)
- Today line, weekend shading
- Filter by tag, status, assignee
**Dependencies**: PL-1, PL-5, Date manipulation, SVG/Canvas rendering

### PL-5 Shared Records (P0)
**Title**: Kanban, Table, Timeline are views of same records
**Description**: Single source of truth for planning data.
**Acceptance Criteria**:
- Edit in any view → immediately reflected in others
- No manual sync needed
- Optimistic UI, background persistence
- Conflict resolution: last-write-wins with toast notification
- Record deleted in one view → gone in all
- New card in any view → appears in all
**Dependencies**: PL-1, PL-2, PL-3, PL-4, Reactive state, WS-2

### PL-6 CSV Import/Export (P1)
**Title**: Round-trip CSV for planning data
**Description**: Exchange planning data with external tools.
**Acceptance Criteria**:
- Export: all cards with all fields; UTF-8 with BOM
- Import: map CSV columns to card fields; preview; create/update/match by ID
- Handle: commas in text, newlines in description, date formats (ISO + locale)
- Import report: created, updated, skipped, errors
- Template CSV download
**Dependencies**: PL-1, PL-5, CSV parser ( PapaParse )

---

## DS — Documents, Study & Presentation

### DS-1 Rich-Text Document (P0)
**Title**: Document object with headings, lists, tables, code blocks, links
**Description**: Full-featured text editor embedded on canvas.
**Acceptance Criteria**:
- Block types: Paragraph, H1–H3, Bullet/Numbered list, Checklist, Code block (syntax highlight), Blockquote, Divider, Table, Image, Embed (iframe)
- Inline formatting: Bold, Italic, Strikethrough, Code, Link, Highlight
- Slash commands for block insertion
- Drag-drop blocks to reorder
- Table: add/remove rows/cols, merge cells, header row
- Arabic RTL in all blocks (CV-6)
- Export to Markdown, HTML
- Focus mode (full-screen)
- Collaborative editing excluded (single-user)
**Dependencies**: Tiptap, CV-6, OB-2 (text blocks)

### DS-2 PDF Import & Annotation (P0)
**Title**: Import PDF pages onto canvas; highlight and annotate
**Description**: PDF pages as canvas objects with overlay annotations.
**Acceptance Criteria**:
- Import: file dialog or drag-drop PDF
- Each page → separate image object (or multi-page frame)
- Pages render at configurable DPI
- **Annotations**: Highlight (color), Underline, Strikethrough, Freehand (pen), Text note, Shape
- Annotations stored as overlay (not modifying source PDF)
- Select PDF page → annotation toolbar
- Export annotated PDF (flattened) P1
- Search text in PDF (PDF.js text layer)
- Large PDFs: lazy page rendering
**Dependencies**: PDF.js, OB-2, Asset storage, CV-6

### DS-3 Links (P1)
**Title**: Links between objects, frames, boards
**Description**: Navigation and reference links.
**Acceptance Criteria**:
- Link from any object to: another object, frame, board, external URL
- Link indicator on source object
- Click → navigate (zoom to object/frame, open board)
- Link manager: list, edit, remove
- Broken link detection (target deleted)
- Bidirectional link display (backlinks) P2
**Dependencies**: CV-4, OB-3, WS-1

### DS-4 Comments (P1)
**Title**: Comment pins with resolve state
**Description**: Personal notes attached to objects.
**Acceptance Criteria**:
- Add comment pin to any object/position
- Thread: multiple replies
- Mark resolved/unresolved
- Filter: all, unresolved, resolved
- @mention self (for task creation) P2
- Comments export with board (WS-5)
- Comments in version history (WS-4)
**Dependencies**: Record/Item extension, WS-4

### DS-5 Presentation Mode (P0)
**Title**: Step through frames as slides
**Description**: Full-screen presentation from frames.
**Acceptance Criteria**:
- Enter from toolbar or shortcut
- Frames = slides in order (OB-3 order list)
- Navigation: arrow keys, click, space, presenter notes (P2)
- Laser pointer (hold key + mouse)
- Exit on Esc
- Auto-hide UI
- Works offline
**Dependencies**: OB-3, CV-1, Full-screen API

### DS-6 Templates (P1)
**Title**: Built-in templates and save-as-template
**Description**: Starter boards for common use cases.
**Acceptance Criteria**:
- Built-in: Retrospective, SWOT, Kanban, Mind Map, Study Sheet
- Template gallery on dashboard create
- Preview thumbnail
- Use template → new board with template content
- Save current board/frame as template
- User templates stored locally
- Template includes: objects, styles, frames, records
**Dependencies**: WS-1, WS-5, OB-3, PL-1

---

## NF — Non-Functional Requirements

### NF-1 Startup Performance
**Target**: < 3 seconds to dashboard on SSD
**Measurement**: Cold start, no cached data

### NF-2 Canvas Performance
**Target**: 60 fps at 1,000 objects; ≥ 30 fps at 5,000
**Measurement**: Pan, zoom, drag operations

### NF-3 Board Load
**Target**: < 2 seconds for 5,000 objects
**Measurement**: Open existing board from dashboard

### NF-4 Memory
**Target**: < 1 GB for 5,000-object board
**Measurement**: RSS after board load + 30s interaction

### NF-5 Privacy
**Target**: Zero outbound network requests
**Verification**: Network monitor during offline test

### NF-6 Security
**Target**: Renderer sandboxed, context isolation, validated imports
**Verification**: Electron security checklist, CSP, IPC allowlist

### NF-7 Accessibility
**Target**: WCAG 2.2 AA; full keyboard operation; visible focus
**Verification**: Axe-core, manual keyboard audit, contrast check

### NF-8 Offline Operation
**Target**: All core workflows work with network disabled
**Verification**: Integration tests with network mock

### NF-9 Crash Safety
**Target**: ≤ 2 seconds data loss on kill
**Verification**: Chaos test (kill during continuous edit)

### NF-10 Portability
**Target**: Export/import round-trip identical
**Verification**: Automated test with all object types

---

## Requirement Dependencies Graph

```
WS-1 ──┬── WS-3 ── WS-4
       ├── WS-5 ── WS-6
       ├── WS-7
       └── WS-8

CV-1 ── CV-2 ──┬── CV-3
               ├── CV-4 ── OB-4
               ├── CV-5 ── OB-3
               ├── CV-6 ── (all text objects)
               ├── CV-7
               └── CV-8

OB-1 ──┬── OB-2
       ├── OB-3 ── DS-5
       ├── OB-4
       └── OB-5

DG-1 ──┬── DG-2
       ├── DG-3
       ├── DG-4
       ├── DG-5
       └── DG-6

PL-1 ──┬── PL-2
       ├── PL-3
       ├── PL-4
       ├── PL-5 (core)
       └── PL-6

DS-1 ──┬── DS-2
       ├── DS-3
       ├── DS-4
       ├── DS-5 (uses OB-3)
       └── DS-6
```

---

## Traceability: Requirement → Milestone

| Requirement | M0 | R1 | R2 | R3 | R4 | R5 | R6 |
|---|---|---|---|---|---|---|---|
| WS-1 | | ● | | | | | |
| WS-2 | ● | | | | | | |
| WS-3 | | ● | | | | | |
| WS-4 | | ● | | | | | |
| WS-5 | | ● | | | | | |
| WS-6 | | ● | | | | | |
| WS-7 | | | | | ● | | |
| WS-8 | | | | | ● | | |
| CV-1 | ● | | | | | | |
| CV-2 | ● | | | | | | |
| CV-3 | | ● | | | | | |
| CV-4 | | ● | | | | | |
| CV-5 | | ● | | | | | |
| CV-6 | ● | | | | | | |
| CV-7 | | ● | | | | | |
| CV-8 | | | | | ● | | |
| OB-1 | | ● | | | | | |
| OB-2 | ● | | | | | | |
| OB-3 | | ● | | | | | |
| OB-4 | | | | | ● | | |
| OB-5 | | | | | ● | | |
| DG-1 | | | ● | | | | |
| DG-2 | | | ● | | | | |
| DG-3 | | | ● | | | | |
| DG-4 | | | ● | | | | |
| DG-5 | | | ● | | | | |
| DG-6 | | | ● | | | | |
| PL-1 | | | | ● | | | |
| PL-2 | | | | ● | | | |
| PL-3 | | | | ● | | | |
| PL-4 | | | | ● | | | |
| PL-5 | | | | ● | | | |
| PL-6 | | | | | ● | | |
| DS-1 | | | | | ● | | |
| DS-2 | | | | | ● | | |
| DS-3 | | | | | ● | | |
| DS-4 | | | | | ● | | |
| DS-5 | | | | | ● | | |
| DS-6 | | | | | ● | | |
| NF-1 | ● | | | | | | |
| NF-2 | ● | | | | | | |
| NF-3 | ● | | | | | | |
| NF-4 | ● | | | | | | |
| NF-5 | | ● | | | | | |
| NF-6 | ● | | | | | | |
| NF-7 | | ● | | | | | |
| NF-8 | | ● | | | | | |
| NF-9 | ● | | | | | | |
| NF-10 | | ● | | | | | |

● = Primary milestone; requirements validated in that milestone