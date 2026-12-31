# Accessibility Guidelines — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Target Standard

**WCAG 2.2 Level AA** — all criteria.

---

## Principles & Coverage

| Principle | Guidelines | Status |
|---|---|---|
| Perceivable | 1.1–1.4 | Required |
| Operable | 2.1–2.5 | Required |
| Understandable | 3.1–3.3 | Required |
| Robust | 4.1 | Required |

---

## Perceivable

### 1.1 Non-text Content
- All icons: `aria-hidden="true"` + adjacent text or `aria-label`
- Images: `alt` text (user-provided for uploads, generated for thumbnails)
- Canvas objects: Exported with metadata; screen reader reads summary via command palette
- Charts/diagrams: Text alternative in properties panel

### 1.2 Time-based Media
- No video/audio content in v1.x
- Screen recording (R5): User adds captions/transcript

### 1.3 Adaptable
- Semantic HTML: `<main>`, `<nav>`, `<aside>`, `<section>`, `<article>`
- Heading hierarchy: H1→H2→H3 (enforced by Tiptap)
- Form labels: `<label for>` or `aria-label`
- Tables: `<thead>`, `<th scope="col|row">`, `<caption>`
- Canvas: ARIA tree view of objects (command palette "List Objects")

### 1.4 Distinguishable
- **Color contrast**: All tokens ≥4.5:1 (3:1 large text, 3:1 UI components)
- **Text resize**: 200% zoom without horizontal scroll (tested)
- **Images of text**: None (all text is real text)
- **Reflow**: Responsive down to 320px (sidebar collapses)
- **Non-text contrast**: Borders, icons, focus rings ≥3:1
- **Text spacing**: Line height ≥1.5, paragraph spacing ≥2× line height, letter spacing ≥0.12em, word spacing ≥0.16em
- **Content on hover/focus**: Tooltips, menus dismissible, hoverable, persistent

---

## Operable

### 2.1 Keyboard Accessible
- **All functionality**: Reachable via keyboard
- **No keyboard traps**: `Esc` exits all modals, menus, tools
- **Shortcuts**: Discoverable in Command Palette (`Ctrl+K`)
- **Character key shortcuts**: Only with modifier (Ctrl, Alt, Shift) or disable option

### 2.2 Enough Time
- No time limits (except user-set timer in R4)
- Timer: Pause, extend, disable
- Autosave: No interruption

### 2.3 Seizures
- No flashing content
- Animations respect `prefers-reduced-motion`

### 2.4 Navigable
- **Skip links**: "Skip to canvas", "Skip to toolbar", "Skip to panels"
- **Focus order**: Logical (toolbar → canvas → panels)
- **Focus visible**: 2px accent ring + 2px offset (always visible)
- **Headings**: Hierarchical, descriptive
- **Labels**: All inputs labeled
- **Multiple ways**: Command palette, keyboard shortcuts, menus, context menus

### 2.5 Input Modalities
- **Pointer gestures**: No multipoint/path-based gestures required (single-click/drag only)
- **Motion actuation**: No motion-only actions
- **Target size**: Minimum 44×44px (comfortable density), 32×32px (compact)
- **Concurrent input**: Keyboard + mouse + pen simultaneously

---

## Understandable

### 3.1 Readable
- **Language**: `lang="en"` default, `lang="ar"` on Arabic boards
- **Mixed content**: `dir="auto"` on textareas, per-block direction in documents
- **Unusual words**: Tooltips for technical terms

### 3.2 Predictable
- **Consistent navigation**: Sidebar, toolbar, panels always same position
- **Consistent identification**: Same icon = same action everywhere
- **Change on request**: No auto-submit, no focus-change navigation

### 3.3 Input Assistance
- **Error identification**: Inline error messages, `aria-invalid`, `aria-describedby`
- **Labels/instructions**: Placeholders + labels, hints
- **Error suggestion**: Specific correction guidance
- **Error prevention**: Confirm destructive actions (delete, discard)

---

## Robust

### 4.1 Compatible
- **Valid HTML**: No duplicate IDs, proper nesting
- **Name/role/value**: All custom components expose via ARIA
- **Status messages**: `aria-live="polite"` for toasts, autosave status
- **Canvas accessibility**: Virtual ARIA tree, command palette navigation

---

## Canvas-Specific Accessibility

### Challenge
Infinite canvas with 5,000 objects is not natively screen-reader navigable.

### Solution: Dual Access

#### 1. Visual Interaction (Mouse/Pen/Touch)
- Standard React Flow interaction
- Selection, drag, transform, connect

#### 2. Non-Visual Navigation (Keyboard/Screen Reader)
- **Command Palette** (`Ctrl+K`): "Select sticky note 3", "Move frame 2 right"
- **Object List** (`Ctrl+Shift+L`): Virtual list of all objects with search
- **Context Commands**: On selection → "Edit", "Duplicate", "Delete", "Connect", "Group"
- **Structural Navigation**: "Next frame", "Previous connector", "Parent frame"

### ARIA Tree (Virtual)

```html
<!-- Invisible to sighted users, exposed to AT -->
<div role="application" aria-label="Canvas" aria-roledescription="Infinite canvas">
  <div role="list" aria-label="Frames">
    <div role="listitem" aria-label="Frame: User Flow">
      <div role="list" aria-label="Objects in frame">
        <div role="listitem" aria-label="Sticky: Login screen" aria-selected="false">
          <button aria-label="Edit sticky note">Edit</button>
        </div>
      </div>
    </div>
  </div>
  <div role="list" aria-label="Connectors">
    <div role="listitem" aria-label="Connector: Login → Dashboard">...</div>
  </div>
</div>
```

### Keyboard Commands (Canvas)

| Action | Shortcut | Context |
|---|---|---|
| Select tool | V | Global |
| Pan tool | H | Global |
| Sticky note | N | Global |
| Shape | S | Global |
| Text | T | Global |
| Pen | P | Global |
| Connector | L | Global |
| Frame | F | Global |
| Select all | Ctrl+A | Canvas focus |
| Deselect | Escape | Canvas focus |
| Delete | Delete/Backspace | Selection |
| Duplicate | Ctrl+D | Selection |
| Group | Ctrl+G | Multi-select |
| Ungroup | Ctrl+Shift+G | Group selection |
| Command palette | Ctrl+K | Global |
| Object list | Ctrl+Shift+L | Canvas focus |
| Zoom in | Ctrl+= | Canvas focus |
| Zoom out | Ctrl+- | Canvas focus |
| Zoom fit | Ctrl+0 | Canvas focus |
| Undo | Ctrl+Z | Global |
| Redo | Ctrl+Y / Ctrl+Shift+Z | Global |

---

## Arabic/RTL Accessibility

### Screen Reader Support
- Arabic content: `lang="ar"`, `dir="rtl"`
- Mixed content: Per-element `dir` + `lang`
- Numbers: Announced correctly in context
- Punctuation: Verbosity settings respected

### Keyboard Navigation
- Logical order (not visual) for cursor movement
- `Home`/`End` navigate by paragraph
- Selection expands logically

### Testing
- NVDA + Arabic Windows
- JAWS + Arabic Windows
- Windows Narrator + Arabic

---

## Testing Checklist (Per Release)

### Automated (CI)
- [ ] axe-core: 0 violations
- [ ] jest-axe: Component tests pass
- [ ] Color contrast: Token validation
- [ ] HTML validation: No errors

### Manual (Keyboard)
- [ ] Tab through entire app — logical order
- [ ] All actions reachable — no mouse required
- [ ] Focus visible everywhere — no lost focus
- [ ] Escape closes all modals/menus
- [ ] Shortcuts work — discoverable in palette
- [ ] Canvas: Command palette navigates objects
- [ ] Canvas: Object list navigates all items

### Manual (Screen Reader)
- [ ] NVDA: Dashboard → Board → Canvas
- [ ] NVDA: Form filling (dialogs, properties)
- [ ] NVDA: Table navigation (Planning)
- [ ] NVDA: Arabic content (mixed RTL/LTR)
- [ ] NVDA: Status announcements (autosave, errors)

### Manual (Visual)
- [ ] 200% zoom — no horizontal scroll, content readable
- [ ] High contrast mode — Windows setting works
- [ ] Reduced motion — animations disabled
- [ ] Color blindness — simulation (protanopia, deuteranopia)
- [ ] Focus indicators — visible in all themes

### Manual (Touch/Pen)
- [ ] Touch targets ≥44px (comfortable) / ≥32px (compact)
- [ ] Pen pressure works
- [ ] No hover-only actions

---

## Accessibility Debt Tracking

| Item | Severity | Target Release | Notes |
|---|---|---|---|
| Canvas ARIA tree full implementation | High | R1 | Command palette + object list MVP |
| PDF annotation screen reader support | Medium | R4 | Overlay annotations need labels |
| Diagram auto-layout announcement | Low | R2 | "Layout applied" toast |
| Mind map keyboard creation | High | R2 | Tab/Enter for children/siblings |

---

## Resources

- WCAG 2.2: https://www.w3.org/TR/WCAG22/
- WAI-ARIA Authoring Practices: https://www.w3.org/WAI/ARIA/apg/
- axe-core: https://github.com/dequelabs/axe-core
- Windows Accessibility: https://learn.microsoft.com/en-us/windows/apps/design/accessibility/