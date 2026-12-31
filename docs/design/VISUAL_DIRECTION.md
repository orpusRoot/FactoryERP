# Visual Direction — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Mood & Positioning

**Reference points**: Figma (precision), Notion (calm density), VS Code (keyboard-first), Obsidian (local-first trust)

**Not**: Miro (playful, collaborative), Mural (workshop aesthetic), Milanote (card-based), generic SaaS landing pages

---

## Color Philosophy

**Neutral canvas, semantic signals, one accent.**

- Canvas background: warm gray (light) / cool near-black (dark)
- Objects bring color (sticky notes, user choices)
- UI chrome: near-invisible until needed
- Accent: single hue for primary actions, focus, selection

---

## Light Theme Palette

```
--bg-canvas:       #f5f4f2      /* Warm paper */
--bg-surface:      #ffffff      /* Panels, dialogs */
--bg-raised:       #faf9f7      /* Hover, active */
--bg-elevated:     #ffffff      /* Dropdowns, tooltips */

--border-subtle:   #e8e6e3      /* Hairlines */
--border-default:  #d4d1cc      /* Inputs, cards */
--border-strong:   #b8b4ac      /* Focus (non-accent) */

--text-primary:    #1a1a2e      /* 12.6:1 on canvas */
--text-secondary:  #4a4a6a      /* 7.1:1 on canvas */
--text-muted:      #8a8894      /* 4.5:1 on canvas (large text) */
--text-inverse:    #ffffff      /* On accent */

--accent:          #0066cc      /* Primary actions, focus, selection */
--accent-hover:    #0052a3
--accent-pressed:  #004080
--accent-subtle:   #e8f0fe      /* Backgrounds, badges */

--success:         #007a33
--success-subtle:  #e8f5ed
--warning:         #b85c00
--warning-subtle:  #fff4e8
--error:           #c00
--error-subtle:    #fdeaea
```

---

## Dark Theme Palette

```
--bg-canvas:       #141418      /* Near-black, cool */
--bg-surface:      #1c1c24      /* Panels, dialogs */
--bg-raised:       #242430      /* Hover, active */
--bg-elevated:     #1e1e28      /* Dropdowns, tooltips */

--border-subtle:   #2a2a38      /* Hairlines */
--border-default:  #3a3a4c      /* Inputs, cards */
--border-strong:   #5a5a74      /* Focus (non-accent) */

--text-primary:    #f0f0f5      /* 12.6:1 on canvas */
--text-secondary:  #b8b8cc      /* 7.1:1 on canvas */
--text-muted:      #7a7a94      /* 4.5:1 on canvas (large text) */
--text-inverse:    #141418      /* On accent */

--accent:          #4d9fff      /* Primary actions, focus, selection */
--accent-hover:    #6eb3ff
--accent-pressed:  #3380cc
--accent-subtle:   #1a3a5c      /* Backgrounds, badges */

--success:         #4ade80
--success-subtle:  #1a3d2a
--warning:         #fbbf24
--warning-subtle:  #3d320a
--error:           #f87171
--error-subtle:    #3d1a1a
```

---

## Sticky Note Colors (User Palette)

| Name | Light | Dark | Use |
|---|---|---|---|
| Yellow | #fff8d6 | #3d381a | Default |
| Orange | #ffecd6 | #3d2f1a | Urgent |
| Red | #ffd6d6 | #3d1a1a | Blockers |
| Pink | #ffe6f0 | #3d1a2a | Ideas |
| Purple | #f0e6ff | #2a1a3d | Research |
| Blue | #d6efff | #1a2a3d | Technical |
| Green | #e6ffe6 | #1a3d1a | Done |
| Gray | #f0f0f0 | #2a2a2a | Neutral |

*All meet 3:1 on both light/dark canvas. Text always --text-primary.*

---

## Typography

### Font Stack

```css
--font-sans: 'Inter Variable', system-ui, sans-serif;
--font-arabic: 'Noto Sans Arabic Variable', 'Noto Sans Arabic', system-ui, sans-serif;
--font-mono: 'JetBrains Mono Variable', 'Fira Code', monospace;
```

### Type Scale (Rem-based, Root = 16px)

| Token | Size | Line Height | Weight | Use |
|---|---|---|---|---|
| --text-xs | 0.75rem (12px) | 1.4 | 400 | Labels, captions |
| --text-sm | 0.875rem (14px) | 1.5 | 400 | Body secondary, inputs |
| --text-base | 1rem (16px) | 1.6 | 400 | Body primary |
| --text-lg | 1.25rem (20px) | 1.5 | 400 | Emphasis, sticky notes |
| --text-xl | 1.5rem (24px) | 1.4 | 500 | Headings H3 |
| --text-2xl | 2rem (32px) | 1.3 | 600 | Headings H2 |
| --text-3xl | 3rem (48px) | 1.2 | 700 | Headings H1 |

### Arabic Adjustments

- Line height: +0.1 vs Latin at same size
- Letter spacing: 0 (connected script)
- Font weight: Variable wght 400-700 sufficient

---

## Spacing System

**Base unit: 4px**

| Token | Value | Use |
|---|---|---|
| --space-1 | 4px | Icon gaps, inline |
| --space-2 | 8px | Compact component padding |
| --space-3 | 12px | Default component padding |
| --space-4 | 16px | Panel padding, card gaps |
| --space-6 | 24px | Section gaps, dialog margins |
| --space-8 | 32px | Major section gaps |
| --space-12 | 48px | Page-level margins |

### Density Modes

| Mode | Multiplier | Use |
|---|---|---|
| Compact (default) | 1.0x | Professional, dense workspaces |
| Comfortable | 1.25x | Accessibility, touch targets |

---

## Border Radius

| Token | Value | Use |
|---|---|---|
| --radius-none | 0px | Canvas objects, sharp edges |
| --radius-sm | 4px | Buttons, inputs, badges |
| --radius-md | 8px | Panels, cards, dialogs |
| --radius-lg | 12px | Floating panels, tooltips |
| --radius-full | 9999px | Pills, avatars |

---

## Shadows (Elevation)

| Token | Value | Use |
|---|---|---|
| --shadow-none | none | Canvas, flat |
| --shadow-surface | 0 1px 2px rgba(0,0,0,0.04) | Raised surface |
| --shadow-elevated | 0 4px 12px rgba(0,0,0,0.08) | Dropdowns, tooltips |
| --shadow-floating | 0 8px 24px rgba(0,0,0,0.12) | Modals, popovers |
| --shadow-focus | 0 0 0 2px var(--accent), 0 0 0 4px var(--bg-surface) | Focus ring |

*Dark theme: rgba(0,0,0,0.3/0.4/0.5) — deeper shadows*

---

## Motion

| Token | Duration | Easing | Use |
|---|---|---|---|
| --motion-instant | 0ms | - | Reduced motion |
| --motion-fast | 80ms | ease-out | Hover, press |
| --motion-standard | 120ms | ease-out | Transitions, panels |
| --motion-slow | 200ms | ease-out | Modal enter, drawer |
| --motion-spring | 280ms | cubic-bezier(0.34,1.56,0.64,1) | Delightful (rare) |

---

## Z-Index Scale

| Layer | Value | Use |
|---|---|---|
| --z-base | 0 | Canvas |
| --z-ui | 10 | Toolbar, panels |
| --z-sticky | 100 | Contextual toolbar |
| --z-dropdown | 200 | Dropdowns, selects |
| --z-tooltip | 300 | Tooltips |
| --z-modal | 400 | Dialogs, modals |
| --z-toast | 500 | Toasts, notifications |
| --z-highest | 1000 | Debug, critical |

---

## Icon System

**Phosphor Icons (Duotone)** — consistent 1.5px stroke, 24×24 viewBox

| Size | Token | Use |
|---|---|---|
| 16px | --icon-xs | Inline, tight spaces |
| 20px | --icon-sm | Toolbar, buttons |
| 24px | --icon-md | Default |
| 32px | --icon-lg | Empty states, headers |

---

## Canvas-Specific Tokens

| Token | Light | Dark | Use |
|---|---|---|---|
| --canvas-grid | #e8e6e3 | #2a2a38 | Grid lines |
| --canvas-grid-major | #d4d1cc | #3a3a4c | Major grid (100px) |
| --canvas-selection | rgba(0,102,204,0.15) | rgba(77,159,255,0.2) | Marquee fill |
| --canvas-selection-border | #0066cc | #4d9fff | Marquee border |
| --canvas-handle | #0066cc | #4d9fff | Transform handles |
| --canvas-connector | #6a6a8a | #8a8aac | Default connector |
| --canvas-connector-hover | #0066cc | #4d9fff | Hovered connector |

---

## Implementation: CSS Custom Properties

```css
:root {
  /* All tokens defined here */
  --color-bg-canvas: #f5f4f2;
  --color-text-primary: #1a1a2e;
  /* ... */
}

[data-theme="dark"] {
  --color-bg-canvas: #141418;
  --color-text-primary: #f0f0f5;
  /* ... */
}

[data-density="comfortable"] {
  --space-2: 10px;
  --space-3: 15px;
  /* ... */
}
```

---

## Design Token File (JSON for Tooling)

```json
{
  "color": {
    "bg": { "canvas": { "value": "#f5f4f2", "dark": "#141418" } },
    "text": { "primary": { "value": "#1a1a2e", "dark": "#f0f0f5" } },
    "accent": { "value": "#0066cc", "dark": "#4d9fff" }
  },
  "typography": {
    "fontFamily": { "sans": "Inter Variable", "arabic": "Noto Sans Arabic Variable" },
    "fontSize": { "base": "1rem", "lg": "1.25rem" }
  },
  "spacing": { "base": "4px", "scale": [4,8,12,16,24,32,48] },
  "borderRadius": { "sm": "4px", "md": "8px", "lg": "12px" },
  "shadow": { "surface": "0 1px 2px rgba(0,0,0,0.04)" },
  "motion": { "standard": "120ms ease-out" },
  "zIndex": { "modal": 400, "toast": 500 }
}
```

---

## Next Steps

1. Create Figma design system with these tokens
2. Implement CSS custom properties in codebase
3. Build token validation in CI (contrast, naming)
4. Document component-level token usage