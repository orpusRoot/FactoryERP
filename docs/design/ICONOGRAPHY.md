# Iconography — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Icon System

**Phosphor Icons (Duotone)** — MIT License

- Consistent 1.5px stroke weight
- 24×24 viewBox
- 900+ icons covering all UI needs
- Duotone style: primary + secondary opacity for depth

---

## Sizing

| Token | Size | Use Case |
|---|---|---|
| `--icon-xs` | 16×16px | Inline text, tight toolbars |
| `--icon-sm` | 20×20px | Toolbar buttons, compact UI |
| `--icon-md` | 24×24px | **Default** — most contexts |
| `--icon-lg` | 32×32px | Empty states, headers, feature cards |

---

## Color Behavior

```css
/* Duotone: currentColor for primary, opacity for secondary */
.icon-duotone {
  color: currentColor;           /* Primary stroke */
}

.icon-duotone [fill] {
  fill: currentColor;
  opacity: 0.4;                  /* Secondary fill */
}

/* Single-tone variants */
.icon-filled {
  color: currentColor;
}

.icon-light {
  color: currentColor;
  opacity: 0.6;
}
```

### Theme Adaptation

- Light theme: `--text-primary` (#1a1a2e) → strong contrast
- Dark theme: `--text-primary` (#f0f0f5) → strong contrast
- Disabled: `--text-muted` → meets 3:1 on backgrounds
- Accent actions: `--accent` → primary actions

---

## Required Icon Set

### Tools (Canvas Toolbar)

| Tool | Icon Name | Shortcut |
|---|---|---|
| Select | `cursor-click` | V |
| Pan | `hand` | H |
| Sticky Note | `note` | N |
| Shape | `square` | S |
| Text | `type` | T |
| Pen | `pen` | P |
| Highlighter | `highlighter` | Shift+P |
| Eraser | `eraser` | E |
| Connector | `link-simple` | L |
| Frame | `frame-corners` | F |
| Laser Pointer | `cursor` | (Presentation) |

### Object Types (Library, Layers)

| Object | Icon Name |
|---|---|
| Sticky Note | `note` |
| Rectangle | `rectangle` |
| Rounded Rectangle | `rounded-rectangle` |
| Ellipse | `circle` |
| Diamond | `diamond` |
| Triangle | `triangle` |
| Arrow Shape | `arrow-right` |
| Line | `minus` |
| Text Block | `text-t` |
| Image | `image` |
| PDF | `file-pdf` |
| Document | `file-text` |
| Freehand | `pencil-line` |
| Mind Map Node | `node` |
| Frame | `frame-corners` |
| Connector | `link-simple` |

### Actions (Contextual Toolbar, Menus)

| Action | Icon Name |
|---|---|
| Copy | `copy` |
| Paste | `paste` |
| Duplicate | `copy-simple` |
| Delete | `trash` |
| Lock | `lock` / `lock-open` |
| Group | `square-half` / `squares-four` |
| Ungroup | `squares-four` / `square-half` |
| Bring Forward | `arrow-up` |
| Send Backward | `arrow-down` |
| Bring to Front | `arrows-up` |
| Send to Back | `arrows-down` |
| Align Left | `align-left` |
| Align Center H | `align-center-horizontal` |
| Align Right | `align-right` |
| Align Top | `align-top` |
| Align Middle | `align-center-vertical` |
| Align Bottom | `align-bottom` |
| Distribute H | `distribute-horizontal` |
| Distribute V | `distribute-vertical` |
| Rotate CCW | `arrow-counter-clockwise` |
| Rotate CW | `arrow-clockwise` |
| Flip H | `flip-horizontal` |
| Flip V | `flip-vertical` |
| Color Picker | `eyedropper` |
| Bold | `bold` |
| Italic | `italic` |
| Underline | `underline` |
| Strikethrough | `strikethrough` |
| Code | `code` |
| Link | `link` |
| Undo | `arrow-uturn-left` |
| Redo | `arrow-uturn-right` |
| Zoom In | `magnifying-glass-plus` |
| Zoom Out | `magnifying-glass-minus` |
| Zoom Fit | `arrows-in-out` |
| Fullscreen | `arrows-out` / `arrows-in` |

### Navigation & UI

| Element | Icon Name |
|---|---|
| Dashboard | `house` |
| Boards | `squares-four` |
| Folders | `folder` / `folder-open` |
| Tags | `tag` |
| Favorites | `star` / `star-four` |
| Trash | `trash` |
| Settings | `gear` / `gear-six` |
| Search | `magnifying-glass` |
| Command Palette | `command` |
| Help | `question` |
| Keyboard Shortcuts | `keyboard` |
| Theme | `moon` / `sun` / `monitor` |
| Density | `layout` |
| Language | `globe` |
| Export | `export` |
| Import | `import` |
| Share | `share` |
| Print | `printer` |
| Presentation | `monitor-play` |
| Timer | `timer` |
| Vote | `circle-dot` / `circle` |
| Comment | `chat-circle` |
| Resolve | `check-circle` |
| Unresolve | `circle` |
| Attachment | `paperclip` |
| Image Upload | `image-square` |
| PDF Import | `file-arrow-up` |

### Diagram Libraries (DG-3)

#### Flowchart
| Shape | Icon Name |
|---|---|
| Terminator | `rounded-rectangle` |
| Process | `rectangle` |
| Decision | `diamond` |
| Data | `cylinder` |
| Document | `file-text` |
| Predefined Process | `squares-four` |
| Manual Input | `hand` |
| Manual Operation | `gear` |

#### UML
| Shape | Icon Name |
|---|---|
| Class | `file-code` |
| Interface | `file-code` (with `«interface»` badge) |
| Actor | `user` |
| Use Case | `ellipse` |
| Component | `cube` |
| Node | `server` |
| Package | `folder` |

#### ERD
| Shape | Icon Name |
|---|---|
| Entity | `rectangle` |
| Weak Entity | `rectangle` (double border) |
| Attribute | `circle` |
| Key Attribute | `circle` (underline) |
| Relationship | `diamond` |
| Identifying Relationship | `diamond` (double border) |

#### BPMN
| Shape | Icon Name |
|---|---|
| Task | `rectangle` (rounded) |
| Event | `circle` (thin) |
| Start Event | `circle` (single thin) |
| End Event | `circle` (thick) |
| Gateway | `diamond` |
| Pool | `rectangle` (large) |
| Lane | `rectangle` (horizontal) |

### Planning (PL-1, PL-2, PL-3, PL-4)

| Element | Icon Name |
|---|---|
| Card | `card` |
| Checklist | `list-checks` |
| Due Date | `calendar` |
| Priority High | `flag` / `triangle-exclamation` |
| Priority Critical | `skull` / `octagon` |
| Tag | `tag` |
| Dependency | `link-simple` |
| Milestone | `diamond` |
| Today Line | `calendar` (with today badge) |

---

## Implementation

### React Component

```tsx
// packages/ui/src/components/Icon.tsx
import { Icon as PhosphorIcon, IconWeight } from '@phosphor-icons/react';

interface IconProps extends React.SVGAttributes<SVGSVGElement> {
  name: string;           // Phosphor icon name (kebab-case)
  weight?: IconWeight;    // 'thin' | 'light' | 'regular' | 'bold' | 'fill' | 'duotone'
  size?: 'xs' | 'sm' | 'md' | 'lg' | number;
  mirrored?: boolean;     // For RTL
}

export function Icon({ name, weight = 'duotone', size = 'md', mirrored, ...props }: IconProps) {
  const IconComponent = PhosphorIcon[name as keyof typeof PhosphorIcon];
  
  if (!IconComponent) {
    console.warn(`Icon "${name}" not found`);
    return <PhosphorIcon name="question" weight={weight} size={size} {...props} />;
  }
  
  const sizeMap = { xs: 16, sm: 20, md: 24, lg: 32 };
  const pixelSize = typeof size === 'number' ? size : sizeMap[size];
  
  return (
    <IconComponent
      weight={weight}
      size={pixelSize}
      style={{
        ...(mirrored && { transform: 'scaleX(-1)' }),
        flexShrink: 0,
      }}
      {...props}
    />
  );
}
```

### RTL Mirroring

```tsx
// Icons that need mirroring in RTL
const MIRRORED_ICONS = new Set([
  'arrow-right', 'arrow-left',
  'chevron-right', 'chevron-left',
  'caret-right', 'caret-left',
  'hand-right', 'hand-left',
  'link-simple-horizontal', // custom
  'connector-arrow', // custom
]);

// Auto-mirror in Icon component
const shouldMirror = mirrored || (dir === 'rtl' && MIRRORED_ICONS.has(name));
```

---

## Custom Icons (OnePillar Specific)

For icons not in Phosphor, create as SVG in `assets/icons/custom/`:

| Custom Icon | Description | Based On |
|---|---|---|
| `connector-elbow` | Elbow connector preview | `link-simple` |
| `connector-curved` | Curved connector preview | `link-simple` |
| `connector-straight` | Straight connector preview | `minus` |
| `frame-navigation` | Frame list item | `frame-corners` |
| `presentation-laser` | Laser pointer dot | `cursor` |
| `kanban-column` | Kanban column header | `rectangle` |
| `timeline-bar` | Timeline bar | `rectangle` |
| `mindmap-root` | Central mind map node | `circle` |
| `mindmap-child` | Child mind map node | `circle` (smaller) |

---

## Usage Guidelines

### Do
- Use `duotone` weight for toolbar/default UI
- Use `bold` for emphasis, empty states
- Use `fill` for active states (toggle buttons)
- Size consistently: `md` (24px) default
- Mirror directional icons in RTL automatically

### Don't
- Mix icon weights in same toolbar
- Use `thin` or `light` (too faint at small sizes)
- Scale icons with CSS transform (use size prop)
- Create custom icons when Phosphor has equivalent
- Use emoji as icons

---

## Accessibility

```tsx
// Decorative icons (hidden from screen readers)
<Icon name="settings" aria-hidden="true" />

// Semantic icons (with label)
<IconButton aria-label="Delete board" onClick={deleteBoard}>
  <Icon name="trash" aria-hidden="true" />
</IconButton>

// Icon + text (icon decorative)
<Button>
  <Icon name="plus" aria-hidden="true" />
  <span>New Board</span>
</Button>

// Status icons (announced via aria-live)
<div aria-live="polite">
  <Icon name="check-circle" color="var(--color-success)" aria-hidden="true" />
  <span>Saved</span>
</div>
```

---

## Export for Development

```json
// packages/ui/src/icons/icon-manifest.json
{
  "version": "1.0",
  "source": "@phosphor-icons/react@2.1.0",
  "weights": ["duotone", "bold", "fill"],
  "categories": {
    "tools": [...],
    "objects": [...],
    "actions": [...],
    "navigation": [...],
    "diagrams": { "flowchart": [...], "uml": [...], "erd": [...], "bpmn": [...] },
    "planning": [...]
  },
  "custom": [...]
}
```

---

## Design Review Checklist

- [ ] All toolbar tools have icons
- [ ] All object types in library have icons
- [ ] All contextual actions have icons
- [ ] All diagram library shapes have icons
- [ ] RTL mirroring tested for directional icons
- [ ] Contrast tested in both themes
- [ ] Sizes consistent across contexts
- [ ] Custom icons documented and in repo