# Component Specification — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Component Categories

### Foundation (Primitives)

| Component | Purpose | Variants | States |
|---|---|---|---|
| `Button` | Primary actions | primary, secondary, ghost, danger, icon-only | default, hover, pressed, disabled, loading |
| `IconButton` | Toolbar actions | size: sm/md/lg, tone: default/subtle | default, hover, pressed, disabled, active |
| `Input` | Text entry | size: sm/md, type: text/search/number | default, focus, error, disabled, readonly |
| `Textarea` | Multi-line text | rows: 3/5/auto, resize: vertical/none | default, focus, error, disabled |
| `Select` | Single choice | searchable, creatable, grouped | default, focus, open, disabled, error |
| `Checkbox` | Boolean toggle | indeterminate support | unchecked, checked, indeterminate, disabled |
| `Radio` | Single from group | group layout: vertical/horizontal | unchecked, checked, disabled |
| `Switch` | Instant boolean | size: sm/md | off, on, disabled |
| `Slider` | Range value | single/dual, step, marks | default, focus, disabled |
| `Tooltip` | Contextual help | position: 12 directions, delay | hidden, visible |

### Navigation

| Component | Purpose | Variants | States |
|---|---|---|---|
| `Sidebar` | Primary navigation | collapsible, persistent | expanded, collapsed, mobile-drawer |
| `NavigationItem` | Sidebar/link item | icon + label, badge, nested | default, hover, active, disabled |
| `Tabs` | View switching | underline/boxed, scrollable | default, active, hover, disabled |
| `Breadcrumbs` | Hierarchical path | max items, ellipsis | default, truncated |
| `CommandPalette` | Fuzzy search actions | sections, recent, shortcuts | closed, open, loading, empty |

### Feedback

| Component | Purpose | Variants | States |
|---|---|---|---|
| `Toast` | Transient notice | success, warning, error, info, action | entering, visible, exiting |
| `Dialog` | Modal confirmation | alert, confirm, form, custom | closed, opening, open, closing |
| `Alert` | Inline message | success, warning, error, info | visible, dismissed |
| `Progress` | Determinate/indeterminate | linear, circular, size | idle, progress, complete |
| `Skeleton` | Loading placeholder | text, circular, rectangular, custom | animating, loaded |
| `EmptyState` | No content | icon, title, description, action | default |

### Layout

| Component | Purpose | Variants | States |
|---|---|---|---|
| `Panel` | Content container | bordered, elevated, padded | default, loading |
| `Card` | Grouped content | interactive, selectable, elevated | default, hover, selected, disabled |
| `Toolbar` | Action grouping | horizontal, vertical, overflow | default, condensed |
| `Separator` | Visual divider | horizontal, vertical | default |
| `ScrollArea` | Custom scroll | native/auto, scrollbars | default, scrolling |
| `ResizablePanel` | Split view | horizontal, vertical, min/max | default, resizing |

### Data

| Component | Purpose | Variants | States |
|---|---|---|---|
| `Table` | Tabular data | sortable, filterable, selectable, virtualized | default, sorting, filtering, loading |
| `Badge` | Status/count | dot, text, icon, removable | default, hover |
| `Avatar` | User/entity | image, initials, fallback, size | default, loading |
| `ContextMenu` | Right-click actions | nested, separators, icons, shortcuts | closed, open, submenu-open |
| `DropdownMenu` | Triggered actions | nested, separators, icons, shortcuts | closed, open |

### Canvas-Specific

| Component | Purpose | Variants | States |
|---|---|---|---|
| `CanvasToolbar` | Tool selection | collapsed/expanded, floating/docked | default, tool-active |
| `SelectionToolbar` | Contextual actions | dynamic per selection | hidden, visible |
| `Minimap` | Canvas overview | interactive, zoom-indicator | default, dragging |
| `ZoomControls` | Zoom manipulation | buttons, slider, fit, percentage | default, dragging |
| `StickyNote` | Canvas object | 8 colors, auto-fit | default, editing, selected, locked |
| `Shape` | Canvas object | 7 kinds, stroke/fill | default, selected, editing |
| `Connector` | Canvas edge | straight/elbow/curved, 5 arrowheads | default, selected, routing, hover |
| `Frame` | Canvas container | titled, ordered, nestable | default, selected, navigating |
| `CanvasContextMenu` | Canvas right-click | tool-aware, selection-aware | closed, open |

---

## Component API Examples

### Button

```tsx
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: 'primary' | 'secondary' | 'ghost' | 'danger' | 'icon';
  size?: 'sm' | 'md' | 'lg';
  loading?: boolean;
  icon?: React.ReactNode;
  iconPosition?: 'start' | 'end';
  fullWidth?: boolean;
}

// Usage
<Button variant="primary" onClick={save}>Save Board</Button>
<Button variant="ghost" icon={<IconTrash />} onClick={delete}>Delete</Button>
<Button variant="danger" loading={deleting}>Deleting...</Button>
```

### Input

```tsx
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label?: string;
  error?: string;
  hint?: string;
  size?: 'sm' | 'md';
  leadingIcon?: React.ReactNode;
  trailingIcon?: React.ReactNode;
  clearable?: boolean;
}

// Usage
<Input
  label="Board Title"
  placeholder="Enter board name"
  value={title}
  onChange={setTitle}
  error={errors.title}
  hint="Max 255 characters"
/>
```

### Select

```tsx
interface SelectOption {
  value: string;
  label: string;
  disabled?: boolean;
  group?: string;
}

interface SelectProps extends Omit<React.SelectHTMLAttributes<HTMLSelectElement>, 'onChange'> {
  options: SelectOption[];
  placeholder?: string;
  searchable?: boolean;
  creatable?: boolean;
  onChange: (value: string | string[]) => void;
  multiple?: boolean;
}

// Usage
<Select
  options={colorOptions}
  placeholder="Choose color"
  value={selectedColor}
  onChange={setSelectedColor}
  searchable
/>
```

### Dialog

```tsx
interface DialogProps {
  open: boolean;
  onClose: () => void;
  title: string;
  description?: string;
  children: React.ReactNode;
  actions?: React.ReactNode;
  size?: 'sm' | 'md' | 'lg' | 'xl' | 'full';
  closeOnOverlayClick?: boolean;
  closeOnEscape?: boolean;
}

// Usage
<Dialog
  open={showDeleteConfirm}
  onClose={() => setShowDeleteConfirm(false)}
  title="Delete Board"
  description="This will move the board to Trash. You can restore it within 30 days."
  actions={
    <>
      <Button variant="ghost" onClick={() => setShowDeleteConfirm(false)}>Cancel</Button>
      <Button variant="danger" onClick={confirmDelete}>Delete</Button>
    </>
  }
>
  <p>Are you sure you want to delete "Project Alpha"?</p>
</Dialog>
```

### Table (TanStack Table)

```tsx
interface ColumnDef<T> {
  accessorKey: keyof T;
  header: string;
  cell?: (info: CellContext<T>) => React.ReactNode;
  sortable?: boolean;
  filterable?: boolean;
  width?: number;
  minWidth?: number;
  maxWidth?: number;
}

interface TableProps<T> {
  columns: ColumnDef<T>[];
  data: T[];
  selection?: {
    mode: 'single' | 'multiple';
    onChange: (rows: T[]) => void;
  };
  sorting?: {
    default?: SortingState;
    onChange: (state: SortingState) => void;
  };
  filtering?: {
    default?: ColumnFiltersState;
    onChange: (state: ColumnFiltersState) => void;
  };
  virtualized?: boolean;
  rowHeight?: number;
}

// Usage
<Table
  columns={kanbanColumns}
  data={cards}
  virtualized
  rowHeight={56}
  selection={{ mode: 'multiple', onChange: setSelectedCards }}
  sorting={{ onChange: setSorting }}
  filtering={{ onChange: setFilters }}
/>
```

### CanvasToolbar

```tsx
interface ToolbarTool {
  id: string;
  icon: React.ReactNode;
  label: string;
  shortcut?: string;
  onSelect: () => void;
  isActive?: boolean;
  disabled?: boolean;
}

interface CanvasToolbarProps {
  tools: ToolbarTool[];
  activeTool: string;
  onToolChange: (toolId: string) => void;
  position?: 'left' | 'right' | 'floating';
  collapsible?: boolean;
}

// Usage
<CanvasToolbar
  tools={[
    { id: 'select', icon: <IconCursorClick />, label: 'Select', shortcut: 'V', onSelect: () => setTool('select') },
    { id: 'pan', icon: <IconHand />, label: 'Pan', shortcut: 'H', onSelect: () => setTool('pan') },
    { id: 'sticky', icon: <IconNote />, label: 'Sticky Note', shortcut: 'N', onSelect: () => setTool('sticky') },
    { id: 'shape', icon: <IconSquare />, label: 'Shape', shortcut: 'S', onSelect: () => setTool('shape') },
    { id: 'text', icon: <IconType />, label: 'Text', shortcut: 'T', onSelect: () => setTool('text') },
    { id: 'pen', icon: <IconPen />, label: 'Pen', shortcut: 'P', onSelect: () => setTool('pen') },
    { id: 'connector', icon: <IconLink />, label: 'Connector', shortcut: 'L', onSelect: () => setTool('connector') },
    { id: 'frame', icon: <IconFrame />, label: 'Frame', shortcut: 'F', onSelect: () => setTool('frame') },
  ]}
  activeTool={activeTool}
  onToolChange={setActiveTool}
  position="left"
  collapsible
/>
```

---

## StickyNote Component Detail

```tsx
interface StickyNoteContent {
  text: string;
  color: StickyColor; // 'yellow' | 'orange' | 'red' | 'pink' | 'purple' | 'blue' | 'green' | 'gray'
  autoFit: boolean;
  fontSize?: number; // override
}

interface StickyNoteNodeProps {
  id: string;
  data: StickyNoteContent;
  selected: boolean;
  onUpdate: (id: string, changes: Partial<StickyNoteContent>) => void;
  onDelete: (id: string) => void;
  onDuplicate: (id: string) => void;
  onColorChange: (id: string, color: StickyColor) => void;
  readOnly?: boolean;
}

// Features:
// - Auto-fit width (max 300px), height grows with text
// - Tab at end creates new note to right
// - Color picker on toolbar
// - Rich text: Ctrl+B, Ctrl+I, Ctrl+U
// - Drag from edge → connector
// - Resize handle (bottom-right) overrides auto-fit
// - Delete/Backspace on empty → delete note
```

---

## Connector Component Detail

```tsx
interface ConnectorStyle {
  strokeColor: string;
  strokeWidth: number;
  strokeStyle: 'solid' | 'dashed' | 'dotted' | 'double';
  sourceArrowhead: ArrowheadType;
  targetArrowhead: ArrowheadType;
  labelBackground?: string;
}

type ArrowheadType = 'none' | 'arrow' | 'circle' | 'diamond' | 'async';

interface ConnectorEdgeProps {
  id: string;
  source: { nodeId: string; anchor: AnchorSpec };
  target: { nodeId: string; anchor: AnchorSpec };
  style: ConnectorStyle;
  label?: string;
  labelPosition: number; // 0-1
  pathType: 'straight' | 'elbow' | 'curved';
  waypoints?: Point[];
  selected: boolean;
  onUpdate: (id: string, changes: Partial<ConnectorEdgeProps>) => void;
  onDelete: (id: string) => void;
}

// Routing:
// - Straight: direct line
// - Elbow: orthogonal, avoids nodes (P2)
// - Curved: bezier with control points
// - Anchors: 9 presets + custom
// - Labels: draggable along path, background badge
```

---

## Frame Component Detail

```tsx
interface FrameContent {
  title: string;
  order: string[]; // item IDs in presentation order
  backgroundColor?: string;
  backgroundOpacity?: number;
}

interface FrameNodeProps {
  id: string;
  data: FrameContent;
  children: React.ReactNode; // Rendered by React Flow as child nodes
  selected: boolean;
  onUpdate: (id: string, changes: Partial<FrameContent>) => void;
  onDelete: (id: string, deleteContents: boolean) => void;
  onNavigate: (id: string) => void; // Zoom to frame
  onReorder: (id: string, newOrder: string[]) => void;
}

// Features:
// - Title editable inline (double-click)
// - Content moves with frame
// - Nestable frames
// - Frame list panel: reorder, rename, navigate
// - Export frame as slide (PNG/SVG/PDF)
// - Delete frame: choose delete contents or ungroup
```

---

## Accessibility Requirements (All Components)

| Requirement | Implementation |
|---|---|
| Keyboard focusable | `tabIndex` management, focus ring |
| Screen reader labels | `aria-label`, `aria-labelledby`, `aria-describedby` |
| State announcement | `aria-live` for toasts, `aria-expanded` for menus |
| Color contrast | Tokens enforce 4.5:1 (3:1 large) |
| Focus visible | `:focus-visible` ring (2px accent + 2px offset) |
| Reduced motion | `@media (prefers-reduced-motion)` disables animations |
| Touch targets | Min 44×44px (comfortable density) |

---

## Component Testing Checklist

| Test | Coverage |
|---|---|
| Render all variants | Visual regression |
| All states | Interactive (hover, focus, disabled, loading, error) |
| Keyboard navigation | Tab, Enter, Space, Escape, Arrows |
| Screen reader | NVDA/JAWS, axe-core |
| RTL layout | Arabic content, mirrored icons |
| Theme switch | Light/dark, no flash |
| Density switch | Compact/comfortable |
| Responsive | Breakpoints, overflow |
| Props validation | TypeScript, runtime (dev) |

---

## Implementation Priority

| Phase | Components |
|---|---|
| **R1 Core** | Button, IconButton, Input, Textarea, Select, Checkbox, Radio, Switch, Tooltip, Sidebar, NavigationItem, Tabs, Toast, Dialog, Alert, Progress, Panel, Card, Toolbar, Separator, ScrollArea, Table, Badge, ContextMenu, DropdownMenu, CanvasToolbar, SelectionToolbar, Minimap, ZoomControls, StickyNote, Shape, Connector, Frame, CanvasContextMenu |
| **R2 Diagrams** | DiagramLibrary, Shape Palette |
| **R3 Planning** | KanbanView, TableView, TimelineView |
| **R4 Docs** | TiptapEditor, PdfViewer, CommentPin, PresentationMode |
| **R5 Prototype** | WireframeKit, PrototypePlayer |

---

## Design-Code Sync

- Figma components match code components 1:1
- Tokens synced via Figma Variables → `@onepillar/design-tokens`
- Component documentation in Storybook (if adopted)
- Visual regression tests in CI