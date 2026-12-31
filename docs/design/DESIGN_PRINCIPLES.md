# Design Principles — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Core Philosophy

**Precision over decoration. Function over form. Calm over noise.**

OnePillar is a tool for thinking, not a canvas for decoration. Every visual decision serves the work.

---

## Principles

### 1. Content First
The canvas is the product. Chrome recedes. Tools appear on demand. Nothing competes with user content.

### 2. Spatial Honesty
Objects behave like physical things. Connectors stay attached. Frames contain. Z-order is visible. No surprise layouts.

### 3. Density with Clarity
Information-dense workspaces are powerful. But density requires hierarchy: clear affordances, visible state, readable text at any zoom.

### 4. Keyboard as First Class
Every action reachable by keyboard. Shortcuts discoverable. Power users never touch the mouse unless they choose to.

### 5. Arabic as Peer, Not Afterthought
RTL is not a mode — it's a first-class layout direction. Mixed content works naturally. Exports match the editor.

### 6. Deterministic Feedback
Every action has immediate, visible response. No mystery loading states. Undo is always available. Crashes lose ≤2 seconds.

### 7. Offline Confidence
No sync indicators. No "saved to cloud" toasts. The file on disk is the truth. Export/import is lossless.

### 8. Calm Professionalism
Neutral color palette. Meaningful motion only. No gamification. No onboarding confetti. Respects long working sessions.

### 9. Accessibility by Default
WCAG AA is the floor, not the ceiling. Focus visible. Contrast guaranteed. Screen readers work. Reduced motion respected.

### 10. Extensible, Not Configurable
Sensible defaults. Few settings. Customization through templates and workflows, not preference panels.

---

## Visual Language

| Attribute | Direction |
|---|---|
| **Color** | Neutral grayscale base + single accent. Semantic colors (error, warning, success) only for state. |
| **Typography** | Inter (Latin) + Noto Sans Arabic. Variable fonts. Scale: 12/14/16/20/24/32. |
| **Spacing** | 4px base unit. 4/8/12/16/24/32/48 scale. Dense (compact) default. |
| **Radius** | 4px (controls), 8px (panels), 12px (cards), 0px (canvas objects). |
| **Shadows** | 3 elevations: surface (none), raised (1px), floating (8px blur). No colored shadows. |
| **Motion** | 120ms standard. 200ms for panel transitions. 0ms for reduced motion. Easing: ease-out. |
| **Icons** | Phosphor (duotone) — consistent stroke, recognizable at 16px. |
| **Borders** | 1px hairline. Focus: 2px accent + 2px offset. |

---

## Anti-Patterns (Explicitly Avoided)

| Pattern | Why |
|---|---|
| Purple gradients | Generic AI-app aesthetic |
| Glowing shadows | Visual noise, distracts from content |
| Gradient text | Unreadable at small sizes, export issues |
| Emoji in UI | Unprofessional, inconsistent rendering |
| "New ✨" badges | Patronizing, clutters interface |
| Pulsing/breathing elements | Distracting, fails reduced motion |
| Uppercase tracked labels | Hard to read, feels like marketing |
| Glossy/glassmorphism | Reduces contrast, pretends depth |
| Rounded everything | Loses spatial precision |

---

## Decision Framework

When in doubt, ask:
1. Does this help the user think?
2. Does it work at 5% zoom and 400% zoom?
3. Does it work in Arabic and English simultaneously?
4. Does it survive a crash?
5. Can I keyboard to it?

If no → don't build it.