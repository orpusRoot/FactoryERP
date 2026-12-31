# Wireframes — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Wireframe Format

Each wireframe includes:
- **Screen**: Name and context
- **Layout**: ASCII/structural representation
- **Key Elements**: Annotated components
- **Responsive Behavior**: Breakpoint changes
- **States**: Default, hover, active, empty, error
- **Annotations**: Interaction notes

---

## WF-01: Dashboard — Empty State

```
┌─────────────────────────────────────────────────────────────────────┐
│ OnePillar                                    [Search boards...]  [⚙] │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌─────────────┐                                                   │
│   │  Filters    │  ┌─────────────────────────────────────────┐    │
│   ├─────────────┤  │                                         │    │
│   │ ★ Favorites │  │                                         │    │
│   │ 📁 Folders  │  │        ┌─────────────────────┐          │    │
│   │   └ Project │  │        │                     │          │    │
│   │   └ Personal│  │        │   📋 No boards yet  │          │    │
│   │ 🏷 Tags     │  │        │                     │          │    │
│   │             │  │        │   Create your first │          │    │
│   │ 🗑 Trash    │  │        │   board to begin    │          │    │
│   └─────────────┘  │        │                     │          │    │
│                    │        │     [+ New Board]   │          │    │
│                    │        │                     │          │    │
│                    │        └─────────────────────┘          │    │
│                    │                                         │    │
│                    └─────────────────────────────────────────┘    │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│  0 boards  •  0 GB  •  Last backup: Never  •  [Settings]           │
└─────────────────────────────────────────────────────────────────────┘
```

**Annotations**:
- Left sidebar: Collapsible (icon-only when collapsed)
- Center: Empty state illustration + primary CTA
- Search: Global (boards + content), `Ctrl+F`
- Footer: Status + settings link

---

## WF-02: Dashboard — With Boards (Grid View)

```
┌─────────────────────────────────────────────────────────────────────┐
│ OnePillar                                    [Search...]  [Grid] [⚙] │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   ┌─────────────┐  ┌──────────┐ ┌──────────┐ ┌──────────┐        │
│   │  Filters    │  │ Board 1  │ │ Board 2  │ │ Board 3  │  ...   │
│   ├─────────────┤  ├──────────┤ ├──────────┤ ├──────────┤        │
│   │ ★ Favorites │  │ ┌──────┐ │ │ ┌──────┐ │ │ ┌──────┐ │        │
│   │ 📁 Folders  │  │ │Thumb │ │ │ │Thumb │ │ │ │Thumb │ │        │
│   │   └ Project │  │ └──────┘ │ │ └──────┘ │ │ └──────┘ │        │
│   │     ● Alpha │  │ "Alpha"  │ │ "Beta"   │ │ "Gamma"  │        │
│   │     ○ Beta  │  │ 📁 Proj  │ │ 📁 Proj  │ │ 📁 Pers  │        │
│   │   └ Personal│  │ 🏷 api   │ │ 🏷 ui    │ │ 🏷 notes │        │
│   │ 🏷 Tags     │  │ 2h ago   │ │ 1d ago   │ │ 3d ago   │        │
│   │             │  │ [⋮]      │ │ [⋮]      │ │ [⋮]      │        │
│   │ 🗑 Trash (2)│  └──────────┘ └──────────┘ └──────────┘        │
│   └─────────────┘                                                │
│                                                                     │
├─────────────────────────────────────────────────────────────────────┤
│  12 boards  •  2.3 GB  •  Last backup: 2h ago  •  [Settings]      │
└─────────────────────────────────────────────────────────────────────┘
```

**Board Card Menu (⋮)**: Open, Rename, Duplicate, Export, Move to Folder, Delete

---

## WF-03: Board Workspace — Default Layout

```
┌─────────────────────────────────────────────────────────────────────┐
│ [☰]  Project Alpha Board          [Search in board...]  [↶] [↷]  [⤓] [▶] [🌙] [≡] │
├──────────┬────────────────────────────────────────────────┬────────┤
│          │                                                │        │
│  TOOL    │                                                │ PANELS │
│  RAIL    │                                                │        │
│          │                                                │ [Layers]│
│  [V]     │                                                │ [Frames]│
│  [H]     │                                                │ [Props] │
│  [N]     │                                                │ [Lib]   │
│  [S]     │                                                │ [Plan]  │
│  [T]     │                                                │         │
│  [P]     │                                                │  ┌────┐ │
│  [L]     │                                                │  │Kanb│ │
│  [F]     │                                                │  │Table│ │
│          │                                                │  │Time │ │
│  ───     │                                                │  └────┘ │
│  [↶]     │                                                │         │
│  [↷]     │                                                │         │
│          │                                                │         │
├──────────┼────────────────────────────────────────────────┼────────┤
│          │  [Saved just now]    X: 1200  Y: 800  100%  3 sel │        │
└──────────┴────────────────────────────────────────────────┴────────┘
```

**Annotations**:
- Tool rail: Fixed 48px, collapsible to icons-only
- Canvas: Fills remaining space, React Flow viewport
- Side panels: Collapsible drawer (320px default), tabbed
- Bottom bar: Status info, theme indicator
- Minimap: Bottom-right overlay (not shown, 200×150)

---

## WF-04: Canvas — With Selection & Contextual Toolbar

```
┌─────────────────────────────────────────────────────────────────────┐
│ Top Bar                                                              │
├──────────┬────────────────────────────────────────────────┬────────┤
│          │                                                │        │
│  TOOL    │   ┌─────────────────────────────────────┐     │ PANELS │
│  RAIL    │   │  ┌─────────────────────────────┐   │     │        │
│          │   │  │  ┌──────┐  ┌──────┐         │   │     │        │
│          │   │  │  │██████│  │██████│         │   │     │        │
│          │   │  │  │Sticky│  │Sticky│         │   │     │        │
│          │   │  │  │ ▼ ▼  │  │ ▼ ▼  │         │   │     │        │
│          │   │  │  └──────┘  └──────┘         │   │     │        │
│          │   │  │                                │   │     │        │
│          │   │  │  ┌──────────────────────┐     │   │     │        │
│          │   │  │  │  ██████████████████   │     │   │     │        │
│          │   │  │  │  │ Shape (Rectangle) │     │   │     │        │
│          │   │  │  │  └──────────────────────┘     │   │     │        │
│          │   │  │                                │   │     │        │
│          │   │  │  ●───────────────────────●       │   │     │        │
│          │   │  │   Connector (elbow)              │   │     │        │
│          │   │  │                                │   │     │        │
│          │   │  └────────────────────────────────┘   │     │        │
│          │   │         ▲                              │     │        │
│          │   │  ┌──────┴──────┐  Contextual Toolbar   │     │        │
│          │   │  │ [🎨] [🔤] [🔗] [📐] [⋮]              │     │        │
│          │   │  └─────────────┘  (floating, on select) │     │        │
│          │   │                                                │     │        │
│          │   │                                                │     │        │
│          │   │                                                │     │        │
│          │   │                                                │     │        │
├──────────┼────────────────────────────────────────────────┼────────┤
│          │  [Saving...]    X: 1200  Y: 800  100%  2 sel     │        │
└──────────┴────────────────────────────────────────────────┴────────┘
```

**Contextual Toolbar Actions** (varies by selection):
- **Sticky**: Color picker, Bold/Italic, Link, Duplicate, Delete
- **Shape**: Fill/Stroke color, Stroke width/style, Arrowheads, Convert to frame
- **Connector**: Type (straight/elbow/curved), Arrowheads, Label, Delete
- **Frame**: Title, Background, Add to presentation, Export
- **Multi-select**: Group, Align, Distribute, Lock, Duplicate, Delete

---

## WF-05: Side Panels — Layers

```
┌─────────────────────────────────────────────────────────────────────┐
│ Side Panels: [Layers ▼] [Frames] [Properties] [Library] [Planning] │
├─────────────────────────────────────────────────────────────────────┤
│ [🔍 Search layers...]                                              │
├─────────────────────────────────────────────────────────────────────┤
│ 📁 Frame: "Data Layer"                    [👁] [🔒] [⋮]          │
│   ├─ 📦 Group: "Auth Flow"              [👁] [🔒] [⋮]          │
│   │  ├─ 🟨 Sticky: "Login API"          [👁] [🔒] [⋮]          │
│   │  ├─ 🟦 Shape: "Database"            [👁] [🔒] [⋮]          │
│   │  └─ 🔗 Connector: "Login → DB"      [👁] [🔒] [⋮]          │
│   ├─ 🟨 Sticky: "Notes"                 [👁] [🔒] [⋮]          │
│   └─ 🖼 Image: "Architecture Diagram"   [👁] [🔒] [⋮]          │
│                                                                     │
│ 📁 Frame: "UI Mockups"                  [👁] [🔒] [⋮]          │
│   ├─ 📄 Document: "User Flow Spec"      [👁] [🔒] [⋮]          │
│   └─ 📝 Text: "Annotations"             [👁] [🔒] [⋮]          │
│                                                                     │
│ 🟨 Sticky: "Global Note"                [👁] [🔒] [⋮]          │
│ 🔗 Connector: "Frame 1 → Frame 2"       [👁] [🔒] [⋮]          │
├─────────────────────────────────────────────────────────────────────┤
│ Drag to reorder  •  Right-click: Rename, Duplicate, Delete, Lock  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-06: Side Panels — Frames (Presentation Order)

```
┌─────────────────────────────────────────────────────────────────────┐
│ Side Panels: [Layers] [Frames ▼] [Properties] [Library] [Planning] │
├─────────────────────────────────────────────────────────────────────┤
│ [+ Add Frame]                    Presentation Order: 1 2 3 4 5    │
├─────────────────────────────────────────────────────────────────────┤
│ 1  ┌─────────────────────────┐  [👁] [✎] [🗑] [⋮]                 │
│    │ Thumb: Data Layer       │  Navigate  Rename  Delete  More   │
│    │ Title: "Data Layer"     │                                    │
│    └─────────────────────────┘                                    │
│                                                                     │
│ 2  ┌─────────────────────────┐  [👁] [✎] [🗑] [⋮]                 │
│    │ Thumb: API Design       │                                    │
│    │ Title: "API Design"     │                                    │
│    └─────────────────────────┘                                    │
│                                                                     │
│ 3  ┌─────────────────────────┐  [👁] [✎] [🗑] [⋮]                 │
│    │ Thumb: UI Flows         │                                    │
│    │ Title: "UI Flows"       │                                    │
│    └─────────────────────────┘                                    │
│                                                                     │
│ 4  ┌─────────────────────────┐  [👁] [✎] [🗑] [⋮]                 │
│    │ Thumb: Database Schema  │                                    │
│    │ Title: "Database"       │                                    │
│    └─────────────────────────┘                                    │
│                                                                     │
│ 5  ┌─────────────────────────┐  [👁] [✎] [🗑] [⋮]                 │
│    │ Thumb: Summary          │                                    │
│    │ Title: "Summary"        │                                    │
│    └─────────────────────────┘                                    │
├─────────────────────────────────────────────────────────────────────┤
│ Drag to reorder presentation  •  Click to navigate to frame       │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-07: Side Panels — Properties (Contextual)

```
┌─────────────────────────────────────────────────────────────────────┐
│ Side Panels: [Layers] [Frames] [Properties ▼] [Library] [Planning] │
├─────────────────────────────────────────────────────────────────────┤
│  Selection: 2 Sticky Notes                                         │
├─────────────────────────────────────────────────────────────────────┤
│  ┌──────────────┐  Geometry                                        │
│  │  Color: [■]  │  X: [1200]  Y: [800]                            │
│  │  Yellow      │  W: [240]  H: [160]                             │
│  │  Orange      │  Rotation: [0°]  ▼                               │
│  │  Red         │  [🔗] Lock aspect ratio                          │
│  │  Pink        │                                                  │
│  │  Purple      │  [Align: ← → ↕]  [Distribute: ↔ ↕]              │
│  │  Blue        │                                                  │
│  │  Green       │  Transform: [Rotate] [Flip H] [Flip V]          │
│  │  Gray        │                                                  │
│  └──────────────┘                                                  │
│                                                                    │
│  Text                                                               │
│  Font: [Inter ▼]  Size: [16 ▼]  [B] [I] [U] [S] [⌨]              │
│  Color: [■] #1a1a2e                                                │
│  Alignment: [←] [↔] [→]  Direction: [Auto ▼]                       │
│                                                                    │
│  Container                                                          │
│  [🔒 Lock]  [👁 Visible]  [📦 Group]  [🗑 Delete]                  │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-08: Side Panels — Library (Shapes)

```
┌─────────────────────────────────────────────────────────────────────┐
│ Side Panels: [Layers] [Frames] [Properties] [Library ▼] [Planning] │
├─────────────────────────────────────────────────────────────────────┤
│ [🔍 Search shapes...]  [Flowchart ▼] [UML] [ERD] [BPMN] [Custom]  │
├─────────────────────────────────────────────────────────────────────┤
│  Flowchart                                                           │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐                │
│  │ ▭  │ │ ⬭  │ │ ◇  │ │ △  │ │ ▭  │ │ ▭  │ │ ➊  │  ...          │
│  │Proc│ │Dec │ │Data│ │Doc │ │Pre │ │Term│ │Conn│                │
│  └────┘ └────┘ └────┘ └────┘ └────┘ └────┘ └────┘                │
│                                                                    │
│  UML                                                                │
│  ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐                │
│  │Class││Intf│ │Actr│ │Use │ │Comp│ │Node│ │Pkg │  ...          │
│  └────┘ └────┘ └────┘ └────┘ └────┘ └────┘ └────┘                │
│                                                                    │
│  Drag any shape to canvas  •  Right-click: Add to favorites      │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-09: Side Panels — Planning (Kanban)

```
┌─────────────────────────────────────────────────────────────────────┐
│ Side Panels: [Layers] [Frames] [Properties] [Library] [Planning ▼] │
├─────────────────────────────────────────────────────────────────────┤
│  [Kanban ▼] [Table] [Timeline]    [+ New Card]  [⋮ Config]        │
├─────────────────────────────────────────────────────────────────────┤
│ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐   │
│ │ BACKLOG     │ │ READY       │ │ IN PROGRESS │ │ DONE        │   │
│ │ (8)         │ │ (3)         │ │ (2/3) ⚠️  │ │ (5)         │   │
│ ├─────────────┤ ├─────────────┤ ├─────────────┤ ├─────────────┤   │
│ │ 🟦 Login    │ │ 🟨 API      │ │ 🟥 Auth     │ │ ✅ Setup    │   │
│ │   #auth     │ │   #api      │ │   #auth     │ │   #infra    │   │
│ │   🔴 High   │ │   🟡 Med    │ │   🔴 High   │ │   🟢 Low    │   │
│ │   📅 3/15   │ │   📅 3/20   │ │   📅 3/18   │ │   ✓ 3/10    │   │
│ ├─────────────┤ ├─────────────┤ ├─────────────┤ ├─────────────┤   │
│ │ 🟨 Dashboard│ │ 🟦 Database │ │ 🟨 Frontend │ │ ✅ CI/CD    │   │
│ │   #ui       │ │   #infra    │ │   #ui       │ │   #infra    │   │
│ ├─────────────┤ ├─────────────┤ ├─────────────┤ ├─────────────┤   │
│ │ [+ Add]     │ │ [+ Add]     │ │ [+ Add]     │ │ [+ Add]     │   │
│ └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘   │
├─────────────────────────────────────────────────────────────────────┤
│ Drag cards between columns  •  Click card for details  •  WIP limit│
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-10: Side Panels — Planning (Table)

```
┌─────────────────────────────────────────────────────────────────────┐
│ Side Panels: [Layers] [Frames] [Properties] [Library] [Planning ▼] │
├─────────────────────────────────────────────────────────────────────┤
│  [Kanban] [Table ▼] [Timeline]    [+ New Card]  [⋮ Columns]       │
├─────────────────────────────────────────────────────────────────────┤
│ ▼ Title          ▼ Status    ▼ Priority  ▼ Due Date   Tags  ✓      │
├─────────────────────────────────────────────────────────────────────┤
│ Login API        In Progress  🔴 High    3/15        auth  2/5     │
│ Database Schema  Ready        🟡 Med     3/20        infra 0/3     │
│ Dashboard UI     Backlog      🟢 Low     3/25        ui    1/4     │
│ Frontend Auth    In Progress  🔴 High    3/18        auth  3/7     │
│ CI/CD Pipeline   Done         🟢 Low     ✓ 3/10     infra 4/4     │
│ API Design       Ready        🟡 Med     3/20        api   2/6     │
│ User Research    Backlog      🟢 Low     3/30        ux    0/2     │
├─────────────────────────────────────────────────────────────────────┤
│ ▼ Sort: Due Date ↑    ▼ Filter: Priority = High    Group: Status  │
│ 8 cards  •  3 High  •  2 In Progress  •  [Export CSV]             │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-11: Side Panels — Planning (Timeline)

```
┌─────────────────────────────────────────────────────────────────────┐
│ Side Panels: [Layers] [Frames] [Properties] [Library] [Planning ▼] │
├─────────────────────────────────────────────────────────────────────┤
│  [Kanban] [Table] [Timeline ▼]    [Day ▼] [Week] [Month]  [+ Card] │
├─────────────────────────────────────────────────────────────────────┤
│ Mar 2025                                                              │
│ ┌───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┬───┐  │
│ │10 │11 │12 │13 │14 │15 │16 │17 │18 │19 │20 │21 │22 │23 │24 │25 │  │
│ ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤  │
│ │   │████████████████████████████████████████████████████████   │  │
│ │   │ Login API (High) ◄────────────────────────────────────── │  │
│ ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤  │
│ │   │   │   │████████████████████████████████████████████████   │  │
│ │   │   │   │ Database Schema (Med) ◄───────────────────────── │  │
│ ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤  │
│ │   │   │   │   │████████████████████████████████████████████   │  │
│ │   │   │   │ Frontend Auth (High) ◄────────────────────────── │  │
│ ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤  │
│ │   │   │   │   │   │████████████████████████████████████████   │  │
│ │   │   │   │   │   │ Dashboard UI (Low) ◄──────────────────── │  │
│ ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤  │
│ │   │   │   │   │   │   │   │████████████████████████████████   │  │
│ │   │   │   │   │   │   │   │ API Design (Med) ◄────────────── │  │
│ ├───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┼───┤  │
│ │◆  │   │   │   │   │   │   │   │   │◆  │   │   │   │   │   │   │
│ │Today                                                     Milestone│  │
│ └───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┴───┘  │
├─────────────────────────────────────────────────────────────────────┤
│ ███ = Card bar  •  ◄ = Dependency  •  ◆ = Milestone  •  Drag to move│
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-12: Modal — Export Dialog

```
┌─────────────────────────────────────────────────────────────────────┐
│ Export Board                                    [×]                 │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  Export As:  [.lboard (Full) ▼]  [PNG]  [SVG]  [PDF]              │
│                                                                     │
│  ─────────────────────────────────────────────────────────────     │
│                                                                     │
│  .lboard Options:                                                   │
│  ☑ Include assets        ☑ Include snapshots  ☐ Compress          │
│                                                                     │
│  ─────────────────────────────────────────────────────────────     │
│                                                                     │
│  Image/PDF Options:                                                 │
│  Scope:     [Selection ▼]  [Current Frame]  [Entire Board]        │
│  Format:    [PNG ▼]  [SVG]  [PDF]                                   │
│  DPI:       [72 ▼]  [150]  [300]  [Custom]                         │
│  Background: [Transparent]  [Canvas Color]  [White]                │
│  ☑ Include grid         ☐ Include hidden layers                    │
│  ☐ Embed fonts (PDF only)                                           │
│                                                                     │
│  ─────────────────────────────────────────────────────────────     │
│                                                                     │
│  [Cancel]                                    [Export] [Export As…] │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-13: Modal — Command Palette (Ctrl+K)

```
┌─────────────────────────────────────────────────────────────────────┐
│ 🔍 Command Palette                                    [Esc to close] │
├─────────────────────────────────────────────────────────────────────┤
│ [Search commands...]                                                │
├─────────────────────────────────────────────────────────────────────┤
│ Recent                                                              │
│ ─────────────────────────────────────────────────────────────      │
│ Export as PNG                    Ctrl+E, P                         │
│ Duplicate Board                  Ctrl+Shift+D                      │
│ New Sticky Note                  N                                 │
│                                                                     │
│ Canvas                                                            │
│ ─────────────────────────────────────────────────────────────      │
│ Zoom to Fit                      Ctrl+0                            │
│ Zoom to Selection                Ctrl+Shift+0                      │
│ Toggle Grid                      Ctrl+G                            │
│ Toggle Snap                      Ctrl+Shift+G                      │
│                                                                     │
│ Board                                                            │
│ ─────────────────────────────────────────────────────────────      │
│ Rename Board                     Ctrl+Shift+R                      │
│ Board Settings                   Ctrl+,                            │
│ Version History                  Ctrl+H                            │
│                                                                     │
│ Export                                                          │
│ ─────────────────────────────────────────────────────────────      │
│ Export as .lboard                Ctrl+Shift+E                      │
│ Export as PNG                    Ctrl+E, P                         │
│ Export as SVG                    Ctrl+E, S                         │
│ Export as PDF                    Ctrl+E, D                         │
│                                                                     │
│ ⌘K • Type to filter  •  ↑↓ navigate  •  Enter execute            │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-14: Modal — Board Settings

```
┌─────────────────────────────────────────────────────────────────────┐
│ Board Settings: "Project Alpha"                        [×]         │
├─────────────────────────────────────────────────────────────────────┤
│ [General] [Kanban] [Grid] [Defaults] [Export]                      │
├─────────────────────────────────────────────────────────────────────┤
│ General                                                             │
│ ─────────────────────────────────────────────────────────────      │
│ Title: [Project Alpha            ]                                 │
│ Folder: [Project ▼]                                                 │
│ Tags: [api] [backend] [+ Add tag]                                  │
│ ★ Favorite: [☐]                                                    │
│                                                                    │
│ Kanban                                                              │
│ ─────────────────────────────────────────────────────────────      │
│ Columns:                                                            │
│  1. Backlog          [☐] WIP: [—]  Color: [■]  [↑] [↓] [🗑]      │
│  2. Ready            [☐] WIP: [—]  Color: [■]  [↑] [↓] [🗑]      │
│  3. In Progress      [☐] WIP: [3]  Color: [■]  [↑] [↓] [🗑]      │
│  4. Done             [☐] WIP: [—]  Color: [■]  [↑] [↓] [🗑]      │
│                                                                     │
│  [+ Add Column]                                                     │
│                                                                    │
│ Grid                                                                │
│ ─────────────────────────────────────────────────────────────      │
│ Size: [20] px    Color: [■]  Opacity: [50%]  Snap: [☑ Enabled]   │
│ Major grid every: [5] lines                                        │
│                                                                    │
│ [Cancel]                                    [Save]                 │
└─────────────────────────────────────────────────────────────────────┘
```

---

## WF-15: Presentation Mode — Full Screen

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                      │
│                                                                      │
│                                                                      │
│                    ┌─────────────────────────┐                      │
│                    │                         │                      │
│                    │      Frame 3:           │                      │
│                    │      "UI Flows"         │                      │
│                    │                         │                      │
│                    │    [Canvas Content]     │                      │
│                    │                         │                      │
│                    │                         │                      │
│                    └─────────────────────────┘                      │
│                                                                      │
│                                                                      │
│                    ◀  [1/5]  ▶     [Esc] Exit     [L] Laser        │
│                                                                      │
└─────────────────────────────────────────────────────────────────────┘
```

**Controls**:
- `→` / `Space` / `Click`: Next frame
- `←`: Previous frame
- `Esc`: Exit
- `L` + Mouse: Laser pointer (red dot)
- `N`: Presenter notes (P2)

---

## Responsive Breakpoints

| Component | ≥1024px (Desktop) | 768-1023px (Tablet) | <768px (Mobile - N/A) |
|---|---|---|---|
| Dashboard Sidebar | Expanded | Collapsible drawer | N/A |
| Tool Rail | Fixed 48px | Collapsible (hamburger) | N/A |
| Side Panels | Fixed 320px | Right drawer | N/A |
| Contextual Toolbar | Floating | Bottom sheet | N/A |
| Modals | Centered | Full-screen | N/A |
| Command Palette | Centered | Full-width | N/A |

---

## State Matrix (Per Component)

| Component | Default | Hover | Active/Focus | Disabled | Loading | Error |
|---|---|---|---|---|---|---|
| Button | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Input | ✓ | ✓ | ✓ | ✓ | — | ✓ |
| Tool Rail Icon | ✓ | ✓ | ✓ (tool active) | — | — | — |
| Board Card | ✓ | ✓ | — | — | — | — |
| Layer Item | ✓ | ✓ | ✓ (selected) | — | — | — |
| Kanban Card | ✓ | ✓ | ✓ (dragging) | — | — | — |
| Table Row | ✓ | ✓ | ✓ (selected) | — | — | — |
| Timeline Bar | ✓ | ✓ | ✓ (dragging) | — | — | — |
| Modal | — | — | ✓ (open) | — | ✓ | — |
| Toast | — | — | ✓ (visible) | — | — | ✓ (type) |

---

## Wireframe Validation Checklist

- [ ] All screens from Information Architecture represented
- [ ] All user flows (FLOW-01 to FLOW-10) have wireframe coverage
- [ ] Empty states for all list/content areas
- [ ] Error states for all failure modes
- [ ] Keyboard navigation paths clear
- [ ] RTL mirroring verified (sidebar right, tool rail right, text alignment)
- [ ] Touch targets ≥44px (comfortable) / ≥32px (compact)
- [ ] Focus indicators shown on all interactive elements
- [ ] Color-blind safe (simulation verified)
- [ ] Reduced motion: animations optional