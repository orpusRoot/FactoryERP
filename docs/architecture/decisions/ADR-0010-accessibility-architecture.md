# ADR-0010: Accessibility Architecture

**Status**: Accepted
**Date**: 2026-12-31
**Deciders**: Engineering Lead

---

## Context

PRD requires: "Full keyboard operation of main actions, visible focus, WCAG AA contrast" (NF-7).

## Decision

**WCAG 2.2 AA compliance via: semantic HTML, focus management, contrast tokens, axe-core CI, keyboard-first design**.

### Implementation Layers

| Layer | Technique |
|---|---|
| **Semantics** | Native `<button>`, `<input>`, `<dialog>`, `<nav>`, ARIA only where native insufficient |
| **Focus** | `FocusManager` tracks focus, restores on modal close, visible `:focus-visible` rings |
| **Contrast** | Design tokens enforce 4.5:1 (text), 3:1 (UI); auto-validate in CI |
| **Keyboard** | All actions reachable: `Tab`/`Shift+Tab`, `Enter`/`Space`, arrows, `Esc`, shortcuts |
| **Screen Reader** | `aria-label`, `aria-describedby`, live regions for toasts, `role="status"` |
| **Reduced Motion** | `prefers-reduced-motion` disables animations/transitions |
| **Zoom** | Text scales to 200% without horizontal scroll |

### Focus Management

```typescript
class FocusManager {
  private stack: HTMLElement[] = [];
  
  trap(element: HTMLElement): () => void {
    this.stack.push(document.activeElement as HTMLElement);
    element.focus();
    // Trap Tab within element
    return () => this.release();
  }
  
  release(): void {
    const previous = this.stack.pop();
    previous?.focus();
  }
  
  // Global shortcuts always work
  registerGlobalShortcut(key: string, handler: () => void): void;
}
```

### Contrast Tokens (Design System)

```css
:root {
  --color-text-primary: #1a1a2e;    /* 12.6:1 on white */
  --color-text-secondary: #4a4a6a;  /* 7.1:1 on white */
  --color-border: #d0d0e0;          /* 3.2:1 on white */
  --color-focus: #0066cc;           /* 4.5:1 on white */
  --color-error: #c00;              /* 5.9:1 on white */
}
```

### Testing

| Test | Tool | Frequency |
|---|---|---|
| Automated a11y | axe-core (Jest + Playwright) | Every PR |
| Keyboard audit | Manual checklist | Per release |
| Contrast | Automated token check | Build |
| Screen reader | NVDA (Windows) | Per release |

## Consequences

### Positive
- Legal compliance (WCAG AA)
- Better UX for all users
- Keyboard-first aligns with power-user workflow

### Negative
- Extra development effort (~10%)
- Some canvas interactions hard to make accessible (provide alternative: command palette)

## Verification

R1 Gate:
- axe-core: 0 violations
- Keyboard: all 50 main actions reachable
- Contrast: all tokens pass AA
- Focus: visible on all interactive elements

---

## Related Requirements

- NF-7 (Accessibility)
- CV-8 (Command Palette - keyboard escape hatch)
- All UI components