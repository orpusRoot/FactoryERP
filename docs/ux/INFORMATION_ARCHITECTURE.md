# Information Architecture — OnePillar

Version: 1.0
Date: 2026-12-31

---

## IA Overview

```
OnePillar
├── Dashboard (Root)
│   ├── Board List
│   ├── Folder Tree
│   ├── Tag Filter
│   ├── Favorites
│   ├── Trash
│   ├── Templates Gallery
│   └── Settings (Global)
│
├── Board Workspace
│   ├── Canvas (Primary)
│   │   ├── Tool Rail (Left)
│   │   ├── Top Bar
│   │   ├── Contextual Toolbar (On Selection)
│   │   ├── Minimap + Zoom (Bottom Right)
│   │   └── Canvas Context Menu
│   │
│   ├── Side Panels (Right - Collapsible Tabs)
│   │   ├── Layers
│   │   ├── Frames
│   │   ├── Properties
│   │   ├── Library (Shapes, Templates)
│   │   └── Planning (Kanban/Table/Timeline)
│   │
│   └── Bottom Bar (Status)
│       ├── Autosave Indicator
│       ├── Cursor Position
│       ├── Selection Count
│       └── Theme Toggle
│
├── Board-Level Modals
│   ├── Export Dialog
│   ├── Import Dialog
│   ├── Version History
│   ├── Board Settings
│   └── Presentation Mode
│
└── Global Modals
    ├── Command Palette (Ctrl+K)
    ├── Keyboard Shortcuts
    ├── About
    └── Update Notification
```

---

## Navigation Map

### Primary Navigation (Dashboard)

| Location | Access | Purpose |
|---|---|---|
| **Boards Grid/List** | Default view | Browse, open, create boards |
| **Folders Tree** | Left sidebar | Hierarchical organization |
| **Tags Filter** | Top filter bar | Cross-folder filtering |
| **Favorites** | Top filter / sidebar | Quick access |
| **Trash** | Sidebar bottom | Deleted boards (30 days) |
| **Templates** | "New Board" → Gallery | Starter boards |

### Secondary Navigation (Board Workspace)

| Location | Access | Purpose |
|---|---|---|
| **Tool Rail** | Left fixed | Tool selection (V/H/N/S/T/P/L/F) |
| **Top Bar** | Top fixed | Board title, undo/redo, export, present, search |
| **Side Panels** | Right, tabbed | Layers, Frames, Properties, Library, Planning |
| **Contextual Toolbar** | Floating, on selection | Object-specific actions |
| **Minimap** | Bottom-right | Overview, zoom, pan |
| **Command Palette** | Ctrl+K | Global action search |

### Tertiary Navigation (Modals/Overlays)

| Modal | Trigger | Purpose |
|---|---|---|
| **Export** | Top bar / Ctrl+E | PNG/SVG/PDF/.lboard |
| **Import** | Dashboard / Ctrl+O | .lboard, PDF, images |
| **Version History** | Top bar | Snapshots, restore |
| **Board Settings** | Top bar menu | Kanban config, grid, snap |
| **Presentation** | Top bar / Ctrl+Shift+P | Frame-based slides |
| **Command Palette** | Ctrl+K | All actions, fuzzy search |

---

## Content Hierarchy

### Dashboard

```
Dashboard
├── Header
│   ├── App Logo + Name
│   ├── Search Boards (Ctrl+F)
│   ├── Filter: All / Favorites / Tags / Folders
│   ├── Sort: Name / Created / Updated / Modified
│   ├── View: Grid / List
│   └── New Board Button
│
├── Sidebar (Collapsible)
│   ├── Favorites
│   ├── Folders (Tree)
│   │   ├── 📁 Project Alpha
│   │   │   ├── Board 1
│   │   │   └── Board 2
│   │   └── 📁 Personal
│   ├── Tags (Cloud)
│   └── Trash (30 days)
│
├── Main Content
│   ├── Board Cards (Grid)
│   │   ├── Thumbnail
│   │   ├── Title
│   │   ├── Folder / Tags
│   │   ├── Updated At
│   │   └── Actions (Menu: Rename, Duplicate, Delete, Export)
│   └── Empty State: "Create your first board"
│
└── Footer
    ├── Status: "X boards, Y GB"
    └── Settings Link
```

### Board Workspace

```
Board Workspace
├── Tool Rail (Left, Fixed Width 48px)
│   ├── Select (V)
│   ├── Pan (H)
│   ├── Sticky (N)
│   ├── Shape (S)
│   ├── Text (T)
│   ├── Pen (P)
│   ├── Connector (L)
│   ├── Frame (F)
│   ├── Separator
│   ├── Undo (Ctrl+Z)
│   ├── Redo (Ctrl+Y)
│   └── More Tools (Overflow)
│
├── Top Bar (Full Width, 48px)
│   ├── Board Menu (Hamburger)
│   ├── Board Title (Editable)
│   ├── Folder/Tag Badges
│   ├── Separator
│   ├── Search in Board (Ctrl+F)
│   ├── Separator
│   ├── Undo/Redo Buttons
│   ├── Separator
│   ├── Export Menu
│   ├── Present Button
│   ├── Separator
│   ├── Theme Toggle
│   └── User Menu (Settings, Shortcuts, About)
│
├── Canvas Area (Flex, Fills Remaining)
│   ├── React Flow Viewport
│   │   ├── Background (Grid/Dots)
│   │   ├── Nodes (Items)
│   │   ├── Edges (Connectors)
│   │   └── Selection Overlay
│   ├── Contextual Toolbar (Floating, On Selection)
│   │   ├── Type-Specific Actions
│   │   ├── Style Controls
│   │   ├── Alignment/Distribution
│   │   └── More Menu
│   └── Minimap (Bottom Right, 200×150)
│       ├── Viewport Indicator
│       ├── Zoom Slider
│       └── Fit/Reset Buttons
│
├── Side Panels (Right, Collapsible, 320px Default)
│   ├── Tabs: Layers | Frames | Properties | Library | Planning
│   │
│   ├── Layers Panel
│   │   ├── Search Layers
│   │   ├── Tree: Frames → Groups → Objects
│   │   ├── Per Item: Visibility, Lock, Name, Drag to Reorder
│   │   └── Context Menu: Rename, Duplicate, Delete, Lock
│   │
│   ├── Frames Panel
│   │   ├── Ordered List (Presentation Order)
│   │   ├── Drag to Reorder
│   │   ├── Per Frame: Title, Thumbnail, Navigate, Hide
│   │   └── Add Frame Button
│   │
│   ├── Properties Panel
│   │   ├── Contextual: Style, Text, Geometry
│   │   ├── Fill/Stroke/Color Pickers
│   │   ├── Font Controls
│   │   ├── Connector Style
│   │   └── Lock/Visibility Toggles
│   │
│   ├── Library Panel
│   │   ├── Tabs: Shapes | Templates | Icons
│   │   ├── Search
│   │   ├── Categories (Flowchart, UML, ERD, BPMN)
│   │   └── Drag to Canvas
│   │
│   └── Planning Panel
│       ├── Tabs: Kanban | Table | Timeline
│       ├── Shared Record List
│       ├── Kanban: Columns, WIP, Drag-Drop
│       ├── Table: Columns, Sort, Filter, Group
│       └── Timeline: Scales, Dependencies, Drag Dates
│
└── Bottom Status Bar (32px)
    ├── Autosave: "Saved just now" / "Saving..." / "Saved 2s ago"
    ├── Cursor: "X: 1200, Y: 800"
    ├── Zoom: "100%"
    ├── Selection: "3 objects"
    └── Theme Indicator
```

---

## User Flows by Screen

### Dashboard → Board

```
Dashboard
  │
  ├─ Click "New Board" → Dialog: Title, Folder → Create → Board Workspace
  ├─ Click Board Card → Board Workspace
  ├─ Right-click Board → Menu → Duplicate/Export/Delete
  ├─ Drag Board to Folder → Move
  ├─ Click Tag → Filtered List
  ├─ Click Folder → Nested List
  └─ Click Trash → Trash View → Restore/Delete Permanently
```

### Board Workspace → Canvas Actions

```
Board Workspace
  │
  ├─ Press N → Sticky at viewport center → Edit text
  ├─ Press S → Shape palette → Click canvas → Shape
  ├─ Press L → Click object A anchor → Drag to object B → Connector
  ├─ Press F → Drag marquee → Frame created around selection
  ├─ Marquee select → Contextual toolbar appears
  ├─ Contextual toolbar → Align/Distribute/Group/Lock/Style
  ├─ Right-click canvas → Context menu (Paste, Grid, Guides)
  ├─ Right-click object → Context menu (Duplicate, Delete, Copy, Link)
  ├─ Ctrl+K → Command Palette → Search "Export PNG" → Execute
  └─ Ctrl+Shift+L → Object List → Search "Sticky" → Navigate
```

### Board Workspace → Planning

```
Planning Panel (Tab)
  │
  ├─ Kanban Tab
  │   ├─ Click "+" in column → Card modal → Create
  │   ├─ Drag card between columns → Status updates
  │   ├─ Click card → Detail modal (Description, Checklist, Dates)
  │   └─ WIP limit → Visual indicator
  │
  ├─ Table Tab
  │   ├─ Click column header → Sort
  │   ├─ Click filter icon → Filter menu
  │   ├─ Drag column → Reorder
  │   ├─ Click cell → Inline edit
  │   └─ Group by column → Collapsible groups
  │
  └─ Timeline Tab
      ├─ Drag bar ends → Change dates
      ├─ Drag dependency handle → Create link
      ├─ Zoom: Day/Week/Month
      └─ Critical path highlight
```

---

## Search & Filter Architecture

### Global Search (Dashboard + Board)

| Scope | Indexed Content | Results |
|---|---|---|
| **All Boards** | Board titles, tags, folder names, item text, record fields | Board cards with snippet |
| **Current Board** | All items, connectors, records, frames, documents, PDF text | Objects + navigate |

### Filter System

| Filter | Applies To | UI |
|---|---|---|
| Folder | Boards | Sidebar tree |
| Tag | Boards | Tag cloud / multi-select |
| Favorite | Boards | Toggle in header |
| Type | Items | Library panel / Layer filter |
| Lock/Visibility | Items | Layers panel |
| Status | Records | Kanban columns / Table filter |
| Priority | Records | Table filter / Kanban badge |
| Date Range | Records | Table filter / Timeline |
| Text | All | Search input (Ctrl+F / Ctrl+K) |

---

## Responsive Behavior

| Breakpoint | Dashboard | Board Workspace |
|---|---|---|
| **Desktop (≥1024px)** | Full sidebar, grid/list | Full tool rail, side panels |
| **Tablet (768-1023px)** | Collapsible sidebar, grid | Tool rail collapsible, side panels drawer |
| **Mobile (<768px)** | Not supported (Windows desktop only) | N/A |

**Note**: Windows desktop app, but responsive for different window sizes and future-proofing.

---

## Settings Architecture

### Global Settings (App-Level)

| Category | Settings |
|---|---|
| **Appearance** | Theme (Light/Dark/System), Density (Compact/Comfortable), Accent Color |
| **Canvas** | Grid Size, Snap Enabled, Auto-fit Sticky, Default Zoom |
| **Editor** | Font Family, Font Size, Auto-save Interval (fixed 2s), Language |
| **Shortcuts** | View All, Customize, Reset to Defaults |
| **Backup** | Folder, Schedule (Daily/Weekly/Manual), Retain Count |
| **Advanced** | Debug Logging, Performance Overlay, Telemetry (Opt-in) |

### Board Settings (Per-Board)

| Category | Settings |
|---|---|
| **Kanban** | Columns (Add/Remove/Rename/Reorder), WIP Limits, Colors |
| **Grid** | Size, Color, Opacity, Snap |
| **Defaults** | Sticky Color, Shape Style, Connector Style, Font |
| **Export** | Default Format, DPI, Include Background |

---

## URL/Deep Link Scheme (Future)

```
onepillar://dashboard                    # Dashboard
onepillar://board/{boardId}              # Open board
onepillar://board/{boardId}/frame/{frameId}  # Open board, zoom to frame
onepillar://board/{boardId}/object/{objectId} # Open board, select object
onepillar://search?q={query}             # Global search
onepillar://settings/{category}          # Settings panel
```

---

## Empty States

| Context | Empty State Content |
|---|---|
| **Dashboard (no boards)** | Illustration + "Create your first board" + CTA |
| **Folder (no boards)** | "This folder is empty" + "New Board" |
| **Trash (empty)** | "Trash is empty. Items deleted 30 days ago are permanently removed." |
| **Search (no results)** | "No boards match 'query'" + "Clear filters" |
| **Board (empty canvas)** | Subtle grid + "Press N for sticky note, S for shape" (toast) |
| **Layers (empty board)** | "No objects yet" |
| **Frames (no frames)** | "Add frames to organize your board" + "Create Frame (F)" |
| **Planning (no records)** | "Create cards to start planning" + "New Card" |
| **Templates (none custom)** | "No custom templates. Save a board as template to start." |
| **Version History (no snapshots)** | "No history yet. Auto-snapshots appear after edits." |

---

## Error States

| Error | User Message | Recovery |
|---|---|---|
| **Disk Full** | "Not enough disk space. Free up space and try again." | Retry button |
| **DB Locked** | "Board is busy. Please wait..." | Auto-retry |
| **Import Failed** | "Could not import file. It may be corrupted or unsupported." | Details link |
| **Export Failed** | "Export failed. Check disk space and permissions." | Retry |
| **Network (Update Check)** | "Could not check for updates. You're offline or the server is unreachable." | Dismiss |
| **Crash Recovery** | "OnePillar recovered your board. Some recent changes may be lost." | View Version History |

---

## IA Validation Checklist

- [ ] All user journeys (J1-J8) have clear paths
- [ ] No orphan screens (every screen reachable)
- [ ] Consistent navigation patterns
- [ ] Keyboard shortcuts documented per screen
- [ ] Empty states for all list/content areas
- [ ] Error states for all failure modes
- [ ] Settings logically grouped
- [ ] Search covers all user content
- [ ] RTL mirroring verified for all layouts