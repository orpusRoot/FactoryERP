# Interaction Design — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Interaction Principles

| Principle | Application |
|---|---|
| **Direct Manipulation** | Objects respond to drag, resize, rotate directly |
| **Progressive Disclosure** | Simple by default, advanced on demand |
| **Consistent Feedback** | Every action has visual/tactile response |
| **Keyboard Parity** | Every mouse action has keyboard equivalent |
| **Forgiving** | Undo everywhere, confirm destructive actions |
| **Performant** | 60fps interactions, no blocking UI |

---

## Interaction Catalog

### 1. Canvas Navigation

| Action | Mouse | Keyboard | Touch/Pen | Feedback |
|---|---|---|---|---|
| **Pan** | Space + drag / MMB drag | Arrow keys (10px), Shift+Arrow (100px) | Two-finger drag | Viewport moves smoothly |
| **Zoom** | Ctrl + wheel | `+` / `-` / `0` (fit) | Pinch | Zoom center at cursor |
| **Zoom to Selection** | — | `Ctrl+Shift+0` | — | Animated transition |
| **Minimap Nav** | Click/drag viewport rect | — | Tap/drag | Viewport follows |

**Zoom Levels**: 5%, 10%, 25%, 50%, 75%, 100%, 150%, 200%, 300%, 400%
**Animation**: 120ms ease-out for programmatic zoom/pan

---

### 2. Object Selection

| Action | Mouse | Keyboard | Feedback |
|---|---|---|---|
| **Single Select** | Click object | Tab (cycle), Shift+Tab (reverse) | Selection handles, contextual toolbar |
| **Multi Select** | Shift+Click | Shift+Arrow (extend) | All selected highlighted |
| **Marquee Select** | Drag on empty canvas | — | Live selection rect, count in toolbar |
| **Select All** | — | `Ctrl+A` (viewport) / `Ctrl+Shift+A` (all) | All objects in viewport/board |
| **Deselect** | Click empty / `Esc` | `Esc` | Selection cleared |
| **Select in Frame** | Double-click frame | Enter on frame in list | Frame contents selected |

**Selection Handles**: 8 handles (corners + edges), 8px, accent color
**Rotation Handle**: Above top-center, appears on hover
**Z-Index Indicators**: Subtle numbering on handles for overlapping

---

### 3. Object Transformation

| Transform | Mouse | Keyboard | Constraints | Feedback |
|---|---|---|---|---|
| **Move** | Drag selected | Arrow (1px), Shift+Arrow (10px) | Snap to grid (config) | Ghost position, snap lines |
| **Resize** | Drag handle | — | Shift: aspect, Alt: center | Live dimensions tooltip |
| **Rotate** | Drag rotation handle | `R` + Arrow (15° snap) | Shift: 15° increments | Angle tooltip, snap lines |
| **Nudge** | — | Arrow keys (selected) | — | Immediate |

**Snap Targets**: Grid, object edges, centers, canvas center
**Snap Distance**: 8px (configurable)
**Snap Visual**: Magnetic lines, subtle highlight

---

### 4. Tool Interactions

#### Select Tool (V)
- Click: Select object
- Drag empty: Marquee
- Drag selected: Move
- Double-click text: Edit in place
- Double-click frame: Navigate to frame

#### Pan Tool (H)
- Drag: Pan canvas
- Click: No action
- Temporary: Space + drag (any tool)

#### Sticky Note (N)
- Click canvas: Create at viewport center
- Type: Auto-fit width (max 300px)
- `Tab` at end: Create next to right
- `Shift+Tab`: Create below
- Drag edge: Connector start
- Color picker: 8 presets + custom

#### Shape (S)
- Click palette: Select shape kind
- Click canvas: Place at default size (150×100)
- Drag canvas: Draw at custom size
- Handles: Resize, rotate

#### Text (T)
- Click canvas: Create text block
- Type: Multi-line, formatting (Ctrl+B/I/U)
- Drag handles: Resize width, height auto

#### Pen (P)
- Pointer down: Start stroke
- Pointer move: Add points (pressure → width)
- Pointer up: End stroke, perfect-freehand smoothing
- Toolbar: Color, width, highlighter mode, eraser

#### Connector (L)
- Hover object: Show anchors (9 presets)
- Click anchor: Start connection
- Drag: Live preview (straight/elbow/curved)
- Hover target: Show valid anchors
- Click anchor: Complete
- `Esc`: Cancel

#### Frame (F)
- Drag marquee: Create around selection
- Click empty: Create empty frame
- Double-click title: Edit
- Drag frame: Move contents with it
- Frame list: Reorder, navigate

---

### 5. Contextual Toolbar

**Appears**: Above selection, floating, 8px offset
**Animation**: 80ms slide-in
**Content by Selection**:

| Selection | Actions |
|---|---|
| **Sticky** | Color (8), Bold, Italic, Link, Duplicate, Delete, More |
| **Shape** | Fill, Stroke, Width, Style, Arrowheads, Convert to Frame, Delete |
| **Text** | Font, Size, Bold, Italic, Underline, Color, Alignment, Direction, Delete |
| **Connector** | Type (Straight/Elbow/Curved), Arrowheads, Label, Delete |
| **Frame** | Title, Background, Add to Presentation, Export, Delete |
| **Multi** | Group, Align (6), Distribute (2), Lock, Duplicate, Delete |
| **Image/PDF** | Replace, Crop, Annotate (PDF), Export, Delete |
| **Document** | Edit, Export, Link, Comment, Delete |
| **Freehand** | Color, Width, Smoothing, Delete |

**More Menu (⋮)**: Lock, Bring Forward/Back, Copy, Paste, Duplicate, Delete

---

### 6. Connector Routing

| Type | Behavior | Anchors |
|---|---|---|
| **Straight** | Direct line | 9 presets + custom |
| **Elbow** | Orthogonal, Manhattan | 9 presets + custom |
| **Curved** | Bezier, auto control points | 9 presets + custom |

**Routing Rules**:
- Avoids other objects (P2: obstacle avoidance)
- Updates live on source/target move
- Waypoints editable (double-click connector)
- Labels draggable along path

**Anchor Presets**: Top, Bottom, Left, Right, Center, Top-Left, Top-Right, Bottom-Left, Bottom-Right

---

### 7. Frame Interactions

| Action | Trigger | Feedback |
|---|---|---|
| **Create** | `F` + drag marquee / click empty | Frame appears, title focused |
| **Navigate** | Click frame in Frames panel / Double-click frame | Animated zoom to frame |
| **Reorder** | Drag in Frames panel | Live reorder, presentation order updates |
| **Rename** | Double-click title / Frame panel edit | Inline edit |
| **Export** | Frame menu → Export | Export dialog pre-filled |
| **Presentation** | Frame added to presentation order | Slide indicator in Present mode |
| **Nest** | Drag frame into another frame | Hierarchy updates |
| **Ungroup** | Frame menu → Ungroup | Contents released, frame deleted |

---

### 8. Planning Views Interactions

#### Kanban
| Action | Interaction |
|---|---|
| **Create Card** | Click `+` in column → Modal → Creates at bottom |
| **Move Card** | Drag between columns → Status updates live |
| **Reorder** | Drag within column → Sort order updates |
| **WIP Limit** | Visual indicator (⚠️) when exceeded, not enforced |
| **Quick Edit** | Click card → Inline title edit / Detail modal |
| **Filter** | Toolbar → Tag/Priority/Assignee → Cards filter |
| **Swimlanes** | P2: Group by tag/assignee |

#### Table
| Action | Interaction |
|---|---|
| **Sort** | Click header → Asc/Desc/None (multi-column: Shift+Click) |
| **Filter** | Header filter icon → Menu → Apply |
| **Group** | Header → Group by → Collapsible sections |
| **Inline Edit** | Click cell → Editor → Enter save, Esc cancel |
| **Column Resize** | Drag header divider |
| **Column Reorder** | Drag header |
| **Row Height** | Compact / Comfortable toggle |

#### Timeline
| Action | Interaction |
|---|---|
| **Change Dates** | Drag bar ends |
| **Move Bar** | Drag bar middle |
| **Create Dependency** | Drag from bar end → Target bar start |
| **Remove Dependency** | Click dependency line → Delete |
| **Zoom Scale** | Toolbar: Day/Week/Month/Quarter |
| **Critical Path** | Highlight toggle |
| **Today Line** | Always visible, labeled |

**Cross-View Sync**: Edit in any view → All views update <16ms (reactive store)

---

### 9. Document Editing (Tiptap)

| Action | Shortcut | Behavior |
|---|---|---|
| **Block Types** | `/` | Slash menu: H1-3, List, Code, Table, Image, Divider |
| **Bold** | `Ctrl+B` | Toggle |
| **Italic** | `Ctrl+I` | Toggle |
| **Underline** | `Ctrl+U` | Toggle |
| **Strikethrough** | `Ctrl+Shift+X` | Toggle |
| **Code** | `Ctrl+E` | Inline code |
| **Link** | `Ctrl+K` | URL input |
| **Heading** | `Ctrl+Alt+1/2/3` | H1/H2/H3 |
| **List** | `Ctrl+Shift+7/8` | Bullet/Numbered |
| **Checklist** | `Ctrl+Shift+9` | Toggle checklist |
| **Table** | `/table` | Insert, then Tab navigation |
| **Undo/Redo** | `Ctrl+Z` / `Ctrl+Y` | Document-local history |
| **RTL Paragraph** | `Ctrl+Shift+R` | Toggle direction |

**Arabic**: `dir="auto"` on blocks, per-block direction override

---

### 10. PDF Annotation

| Tool | Interaction |
|---|---|
| **Highlight** | Drag on text → Color picker → Highlight persists |
| **Underline** | Drag on text → Color → Underline |
| **Strikethrough** | Drag on text → Color → Strikethrough |
| **Freehand** | Pen tool → Draw on page → Stroke saved |
| **Text Note** | Click → Type → Pinned note icon |
| **Shape** | Shape tool → Draw on page |
| **Eraser** | Eraser tool → Remove annotations |
| **Navigate** | Thumbnails / Page input / Arrow keys |

**Annotation Layer**: Separate from PDF, exported as overlay

---

### 11. Mind Map

| Action | Keyboard | Mouse |
|---|---|---|
| **Add Child** | `Tab` | Click `+` on node |
| **Add Sibling** | `Enter` | Click `+` on parent |
| **Edit** | `F2` / Double-click | Double-click |
| **Collapse/Expand** | `Space` | Click chevron |
| **Reparent** | — | Drag node to new parent |
| **Delete** | `Delete` | Context menu |
| **Navigate** | Arrow keys | Click |

**Auto-Layout**: Elkjs radial/tree, recalculates on change

---

### 12. Command Palette (Ctrl+K)

| Behavior | Detail |
|---|---|
| **Open** | `Ctrl+K` (global) |
| **Search** | Fuzzy, matches label + shortcut |
| **Sections** | Recent, Canvas, Board, Export, View, Edit, Settings |
| **Execute** | `Enter` |
| **Navigate** | `↑`/`↓`, `Tab` (sections) |
| **Close** | `Esc`, click outside, execute |
| **Recent** | Last 5 commands, persists |

---

### 13. Dialogs & Modals

| Pattern | Behavior |
|---|---|
| **Focus Trap** | Tab cycles within, `Esc` closes |
| **Focus Restore** | Returns to trigger element on close |
| **Backdrop** | Click closes (except confirmation) |
| **Enter** | Primary action (default button) |
| **Validation** | Inline errors, submit disabled until valid |
| **Loading** | Spinner on primary, disable inputs |
| **Sizes** | sm (400px), md (560px), lg (720px), xl (960px), full |

---

### 14. Toasts & Notifications

| Type | Duration | Action |
|---|---|---|
| **Info** | 4s | Dismissible |
| **Success** | 3s | Auto-dismiss |
| **Warning** | 6s | Dismissible, action button |
| **Error** | Persistent | Dismissible, action button |
| **Autosave** | Transient | "Saved just now" → "Saved 2s ago" |

**Position**: Bottom-right, stacked
**Max Visible**: 3
**Live Region**: `aria-live="polite"`

---

### 15. Drag & Drop

| Source | Target | Feedback |
|---|---|---|
| **Library → Canvas** | Canvas | Ghost preview, snap on drop |
| **File → Canvas** | Canvas | Import progress, placed at drop |
| **File → Dashboard** | Board list | Import dialog |
| **Card → Column** | Kanban | Column highlight, live preview |
| **Row → Row** | Table | Insert line indicator |
| **Frame → Frame** | Frames panel | Nest indicator |
| **Layer → Layer** | Layers panel | Reorder line |

**Accessibility**: Keyboard alternative for all drag operations (cut/paste, move commands)

---

### 16. Keyboard Shortcuts (Complete Map)

#### Global
| Shortcut | Action |
|---|---|
| `Ctrl+N` | New Board |
| `Ctrl+O` | Import |
| `Ctrl+S` | Manual Save (autosave is automatic) |
| `Ctrl+Shift+S` | Export |
| `Ctrl+K` | Command Palette |
| `Ctrl+Shift+K` | Keyboard Shortcuts |
| `Ctrl+,` | Settings |
| `Ctrl+Z` | Undo |
| `Ctrl+Y` / `Ctrl+Shift+Z` | Redo |
| `Ctrl+F` | Search (Dashboard: boards, Board: objects) |
| `Ctrl+Shift+F` | Global Search |
| `F11` | Fullscreen |
| `Ctrl+Q` | Quit |

#### Canvas
| Shortcut | Action |
|---|---|
| `V` | Select Tool |
| `H` | Pan Tool |
| `N` | Sticky Note |
| `S` | Shape |
| `T` | Text |
| `P` | Pen |
| `L` | Connector |
| `F` | Frame |
| `Escape` | Deselect / Exit Tool |
| `Ctrl+A` | Select All (viewport) |
| `Ctrl+Shift+A` | Select All (board) |
| `Delete` / `Backspace` | Delete Selection |
| `Ctrl+D` | Duplicate |
| `Ctrl+G` | Group |
| `Ctrl+Shift+G` | Ungroup |
| `Ctrl+Shift+L` | Object List |
| `+` / `=` | Zoom In |
| `-` | Zoom Out |
| `0` | Zoom to Fit |
| `Shift+0` | Zoom to Selection |
| `Space` + Drag | Pan (any tool) |
| `Arrow` | Nudge Selection (1px) |
| `Shift+Arrow` | Nudge Selection (10px) |
| `R` | Rotate Mode (then Arrow) |

#### Editing
| Shortcut | Action |
|---|---|
| `Enter` | Confirm / New Paragraph |
| `Shift+Enter` | Line Break |
| `Tab` | Next Sticky / Indent / Next Cell |
| `Shift+Tab` | Prev Sticky / Outdent / Prev Cell |
| `Ctrl+B` | Bold |
| `Ctrl+I` | Italic |
| `Ctrl+U` | Underline |
| `Ctrl+E` | Inline Code |
| `Ctrl+K` | Link (in text) |

#### Navigation
| Shortcut | Action |
|---|---|
| `Ctrl+1` | Dashboard |
| `Ctrl+2` | Board (if open) |
| `Ctrl+Tab` | Next Panel Tab |
| `Ctrl+Shift+Tab` | Prev Panel Tab |
| `Alt+1/2/3/4/5` | Layers/Frames/Props/Library/Planning |

---

### 17. State Transitions

| From | To | Trigger | Animation |
|---|---|---|---|
| Dashboard | Board Workspace | Click board / Enter | 120ms slide |
| Board | Dashboard | Close tab / Breadcrumbs | 120ms slide |
| Tool Inactive | Tool Active | Click tool / Shortcut | Instant |
| No Selection | Selection | Click / Marquee | 80ms toolbar slide-in |
| Selection | Multi-Selection | Shift+Click / Marquee | Instant |
| Editing Text | Not Editing | Blur / Esc / Enter | 80ms |
| Normal | Presentation | Present button / Shortcut | 200ms fade |
| Light Theme | Dark Theme | Toggle / System change | 120ms cross-fade |

---

### 18. Error & Edge Case Handling

| Scenario | Handling |
|---|---|
| **Drag off canvas** | Constrain to canvas bounds + 1000px margin |
| **Resize below minimum** | Clamp to 20×20px |
| **Connector self-loop** | Prevent, show toast |
| **Circular dependency** | Prevent, show toast with undo |
| **Paste huge image** | Downsample to 4K max, show progress |
| **Import corrupt .lboard** | Validate checksums, specific error, offer re-download |
| **Disk full** | Pause autosave, toast, retry on space |
| **Pen pressure missing** | Default to 1.0, show notice once |
| **Font missing** | Fallback to Noto Sans Arabic, log warning |

---

### 19. Accessibility Interaction Details

| Interaction | Keyboard | Screen Reader |
|---|---|---|
| **Canvas Nav** | Arrows, `Ctrl+Arrows` | Object list (`Ctrl+Shift+L`) |
| **Select Object** | `Tab`/`Shift+Tab` | Announced: "Sticky note, Login API, selected" |
| **Move Object** | Arrow keys | "Moved to X: 1200, Y: 800" |
| **Connector** | `L` → Arrow to target | "Connector created, Login API to Database" |
| **Command Palette** | `Ctrl+K` | "Command palette, search commands" |
| **Toast** | Auto-announced | `aria-live="polite"` |
| **Dialog** | Focus trapped | Title + description announced |

---

### 20. Reduced Motion

When `prefers-reduced-motion: reduce`:
- All transitions: 0ms
- Animations: Disabled
- Auto-advance: Disabled
- Parallax: Disabled
- Smooth scroll: Instant

---

## Interaction Validation Checklist

- [ ] Every mouse action has keyboard equivalent
- [ ] All tools have clear activation/deactivation
- [ ] Selection states visually distinct
- [ ] Feedback within 100ms for all actions
- [ ] Undo available for all mutations
- [ ] Destructive actions confirmed
- [ ] Focus management correct (traps, restore)
- [ ] ARIA labels on all custom components
- [ ] Touch targets ≥44px (comfortable)
- [ ] Reduced motion respected
- [ ] RTL mirroring for all directional interactions
- [ ] Pen pressure works on Windows Ink devices