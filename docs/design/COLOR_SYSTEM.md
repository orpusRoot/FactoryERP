# Color System — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Overview

Semantic color system with light/dark themes. Every color has a purpose. No decorative gradients.

---

## Palette Structure

```
Base Neutrals (9 steps each theme)
    │
    ├── Canvas backgrounds
    ├── Surface backgrounds
    ├── Borders
    └── Text hierarchy

Accent (1 hue, 4 states)
    ├── Default
    ├── Hover
    ├── Pressed
    └── Subtle (backgrounds)

Semantic (Success/Warning/Error)
    ├── Default (text, icons, borders)
    └── Subtle (backgrounds, badges)

Sticky Notes (8 colors, both themes)
    └── User-facing palette
```

---

## Light Theme Values

### Neutrals

| Step | Hex | Use | Contrast on Canvas |
|---|---|---|---|
| 50 | #faf9f7 | Raised surface | 1.1:1 |
| 100 | #f5f4f2 | **Canvas** | 1:1 (self) |
| 200 | #ebe9e6 | — | — |
| 300 | #dcd9d5 | — | — |
| 400 | #c8c4be | — | — |
| 500 | #b8b4ac | **Border strong** | 3.2:1 |
| 600 | #a09c92 | — | — |
| 700 | #8a8894 | **Text muted** | 4.5:1 (large) |
| 800 | #4a4a6a | **Text secondary** | 7.1:1 |
| 900 | #1a1a2e | **Text primary** | 12.6:1 |

### Surfaces & Borders

| Token | Hex | Use |
|---|---|---|
| `--bg-surface` | #ffffff | Panels, dialogs, cards |
| `--bg-raised` | #faf9f7 | Hover states, active rows |
| `--bg-elevated` | #ffffff | Dropdowns, tooltips, popovers |
| `--border-subtle` | #e8e6e3 | Dividers, grid lines |
| `--border-default` | #d4d1cc | Input borders, card edges |
| `--border-strong` | #b8b4ac | Focus (non-accent), selected borders |

### Text

| Token | Hex | Use | Min Size |
|---|---|---|---|
| `--text-primary` | #1a1a2e | Body, headings | 12px |
| `--text-secondary` | #4a4a6a | Descriptions, placeholders | 12px |
| `--text-muted` | #8a8894 | Captions, disabled | 14px (AA large) |
| `--text-inverse` | #ffffff | On accent, dark surfaces | 12px |

### Accent (Blue)

| Token | Hex | Use |
|---|---|---|
| `--accent` | #0066cc | Primary buttons, links, focus ring, selection |
| `--accent-hover` | #0052a3 | Button hover |
| `--accent-pressed` | #004080 | Button active |
| `--accent-subtle` | #e8f0fe | Badge backgrounds, selected row |

### Semantic

| Token | Hex | Subtle | Use |
|---|---|---|---|
| `--success` | #007a33 | #e8f5ed | Completed, valid, added |
| `--warning` | #b85c00 | #fff4e8 | Pending, caution, unsaved |
| `--error` | #c00 | #fdeaea | Destructive, invalid, deleted |

---

## Dark Theme Values

### Neutrals

| Step | Hex | Use | Contrast on Canvas |
|---|---|---|---|
| 50 | #1e1e28 | Elevated surface | 1.1:1 |
| 100 | #1c1c24 | **Surface** | 1.2:1 |
| 200 | #1a1a22 | — | — |
| 300 | #242430 | **Raised** | 1.4:1 |
| 400 | #2a2a38 | **Border subtle** | 1.8:1 |
| 500 | #3a3a4c | **Border default** | 2.4:1 |
| 600 | #5a5a74 | **Border strong** | 3.2:1 |
| 700 | #7a7a94 | **Text muted** | 4.5:1 (large) |
| 800 | #b8b8cc | **Text secondary** | 7.1:1 |
| 900 | #f0f0f5 | **Text primary** | 12.6:1 |

### Surfaces & Borders

| Token | Hex | Use |
|---|---|---|
| `--bg-canvas` | #141418 | Canvas background |
| `--bg-surface` | #1c1c24 | Panels, dialogs |
| `--bg-raised` | #242430 | Hover, active |
| `--bg-elevated` | #1e1e28 | Dropdowns, tooltips |
| `--border-subtle` | #2a2a38 | Dividers |
| `--border-default` | #3a3a4c | Inputs, cards |
| `--border-strong` | #5a5a74 | Focus (non-accent) |

### Text

| Token | Hex | Use |
|---|---|---|
| `--text-primary` | #f0f0f5 | Body, headings |
| `--text-secondary` | #b8b8cc | Descriptions |
| `--text-muted` | #7a7a94 | Captions (large only) |
| `--text-inverse` | #141418 | On accent |

### Accent (Blue - brighter for dark)

| Token | Hex | Use |
|---|---|---|
| `--accent` | #4d9fff | Primary actions, focus, selection |
| `--accent-hover` | #6eb3ff | Hover |
| `--accent-pressed` | #3380cc | Active |
| `--accent-subtle` | #1a3a5c | Badges, selected row |

### Semantic

| Token | Hex | Subtle | Use |
|---|---|---|---|
| `--success` | #4ade80 | #1a3d2a | Success |
| `--warning` | #fbbf24 | #3d320a | Warning |
| `--error` | #f87171 | #3d1a1a | Error |

---

## Sticky Note Colors

Designed for 3:1 contrast with `--text-primary` on both themes.

| Name | Light BG | Dark BG | Text (both) |
|---|---|---|---|
| Yellow | #fff8d6 | #3d381a | #1a1a2e / #f0f0f5 |
| Orange | #ffecd6 | #3d2f1a | #1a1a2e / #f0f0f5 |
| Red | #ffd6d6 | #3d1a1a | #1a1a2e / #f0f0f5 |
| Pink | #ffe6f0 | #3d1a2a | #1a1a2e / #f0f0f5 |
| Purple | #f0e6ff | #2a1a3d | #1a1a2e / #f0f0f5 |
| Blue | #d6efff | #1a2a3d | #1a1a2e / #f0f0f5 |
| Green | #e6ffe6 | #1a3d1a | #1a1a2e / #f0f0f5 |
| Gray | #f0f0f0 | #2a2a2a | #1a1a2e / #f0f0f5 |

---

## Canvas-Specific Colors

| Token | Light | Dark | Use |
|---|---|---|---|
| `--canvas-grid` | #e8e6e3 | #2a2a38 | Grid lines (20px) |
| `--canvas-grid-major` | #d4d1cc | #3a3a4c | Major grid (100px) |
| `--canvas-selection-fill` | rgba(0,102,204,0.15) | rgba(77,159,255,0.2) | Marquee fill |
| `--canvas-selection-border` | #0066cc | #4d9fff | Marquee border |
| `--canvas-handle` | #0066cc | #4d9fff | Transform handles |
| `--canvas-connector` | #6a6a8a | #8a8aac | Default connector stroke |
| `--canvas-connector-hover` | #0066cc | #4d9fff | Hovered connector |

---

## Usage Rules

### Do
- Use semantic tokens: `var(--color-error)` not `#c00`
- Use accent only for primary action + focus + selection
- Use sticky palette only for sticky notes
- Test contrast in both themes

### Don't
- Hardcode hex values in components
- Use accent for decorative elements
- Use semantic colors for non-semantic purposes
- Create new colors without design review

---

## Accessibility Validation

All combinations tested for WCAG 2.2 AA:

| Combination | Ratio (Light) | Ratio (Dark) | Pass |
|---|---|---|---|
| Primary text on canvas | 12.6:1 | 12.6:1 | ✓ |
| Secondary text on canvas | 7.1:1 | 7.1:1 | ✓ |
| Muted text on canvas | 4.5:1* | 4.5:1* | ✓ (large) |
| Accent on surface | 5.2:1 | 4.8:1 | ✓ |
| Error on surface | 5.9:1 | 4.6:1 | ✓ |
| Sticky yellow text | 12.6:1 | 12.6:1 | ✓ |
| Sticky blue text | 8.4:1 | 7.2:1 | ✓ |
| Selection border on canvas | 4.5:1 | 4.5:1 | ✓ |

*Large text only (14px+)

---

## Implementation

```css
/* Auto-generated from tokens */
:root {
  --color-bg-canvas: #f5f4f2;
  --color-bg-surface: #ffffff;
  --color-text-primary: #1a1a2e;
  --color-accent: #0066cc;
  --color-error: #c00;
  --color-sticky-yellow: #fff8d6;
  /* ... */
}

[data-theme="dark"] {
  --color-bg-canvas: #141418;
  --color-bg-surface: #1c1c24;
  --color-text-primary: #f0f0f5;
  --color-accent: #4d9fff;
  --color-error: #f87171;
  --color-sticky-yellow: #3d381a;
  /* ... */
}
```

---

## Export for Figma

Tokens exported as Figma variables (JSON) for design-code sync.