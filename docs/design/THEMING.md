# Theming — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Theme Architecture

### Theme Modes

| Mode | Description | Persistence |
|---|---|---|
| `light` | Force light theme | User setting |
| `dark` | Force dark theme | User setting |
| `system` | Follow Windows "Choose your mode" | Default |

### Theme Resolution

```typescript
function resolveTheme(): 'light' | 'dark' {
  const setting = settings.get('ui.theme'); // 'light' | 'dark' | 'system'
  
  if (setting === 'light') return 'light';
  if (setting === 'dark') return 'dark';
  
  // System preference
  return window.matchMedia('(prefers-color-scheme: dark)').matches 
    ? 'dark' 
    : 'light';
}
```

### CSS Implementation

```css
/* Root tokens (light defaults) */
:root {
  --color-bg-canvas: #f5f4f2;
  --color-text-primary: #1a1a2e;
  --color-accent: #0066cc;
  /* ... all tokens */
}

/* Dark theme override */
[data-theme="dark"] {
  --color-bg-canvas: #141418;
  --color-text-primary: #f0f0f5;
  --color-accent: #4d9fff;
  /* ... all tokens */
}

/* System preference (fallback when no explicit theme) */
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --color-bg-canvas: #141418;
    --color-text-primary: #f0f0f5;
    --color-accent: #4d9fff;
    /* ... */
  }
}
```

### React Theme Provider

```typescript
// packages/ui/src/theme/ThemeProvider.tsx
interface ThemeContextValue {
  theme: 'light' | 'dark';
  resolvedTheme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark' | 'system') => void;
  density: 'compact' | 'comfortable';
  setDensity: (density: 'compact' | 'comfortable') => void;
  accentColor: string; // HSL string, default from tokens
  setAccentColor: (color: string) => void;
}

const ThemeContext = createContext<ThemeContextValue>(null!);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [setting, setSetting] = useSetting('ui.theme', 'system');
  const [density, setDensity] = useSetting('ui.density', 'compact');
  const [accent, setAccent] = useSetting('ui.accentColor', null);
  
  const resolvedTheme = useMemo(() => 
    setting === 'system' 
      ? (window.matchMedia('(prefers-color-scheme: dark)').matches ? 'dark' : 'light')
      : setting
  , [setting]);
  
  // Apply to document
  useEffect(() => {
    document.documentElement.dataset.theme = resolvedTheme;
    document.documentElement.dataset.density = density;
    
    if (accent) {
      document.documentElement.style.setProperty('--color-accent', accent);
      // Compute hover/pressed/subtle from accent
    }
  }, [resolvedTheme, density, accent]);
  
  // Listen for system changes
  useEffect(() => {
    if (setting !== 'system') return;
    const media = window.matchMedia('(prefers-color-scheme: dark)');
    const handler = () => forceUpdate();
    media.addEventListener('change', handler);
    return () => media.removeEventListener('change', handler);
  }, [setting]);
  
  return (
    <ThemeContext.Provider value={{ theme: setting, resolvedTheme, setTheme: setSetting, density, setDensity, accentColor: accent, setAccentColor: setAccent }}>
      {children}
    </ThemeContext.Provider>
  );
}
```

---

## Accent Color Customization

### User Setting

- Default: Token accent (`#0066cc` light / `#4d9fff` dark)
- User can pick any hue (color picker in Settings)
- System generates: default, hover, pressed, subtle variants

### Generation Algorithm

```typescript
function generateAccentVariants(hsl: string): AccentTokens {
  const [h, s, l] = hsl.match(/\d+/g)!.map(Number);
  
  return {
    default: `hsl(${h}, ${s}%, ${l}%)`,
    hover: `hsl(${h}, ${s}%, ${Math.max(l - 10, 10)}%)`,
    pressed: `hsl(${h}, ${s}%, ${Math.max(l - 20, 5)}%)`,
    subtle: `hsl(${h}, ${Math.min(s * 0.3, 30)}%, ${Math.min(l + 30, 90)}%)`,
  };
}
```

### Application

```css
/* Applied via ThemeProvider effect */
:root {
  --color-accent: hsl(214, 100%, 40%);
  --color-accent-hover: hsl(214, 100%, 30%);
  --color-accent-pressed: hsl(214, 100%, 20%);
  --color-accent-subtle: hsl(214, 30%, 90%);
  
  /* Focus ring uses accent */
  --shadow-focus: 0 0 0 2px var(--color-accent), 0 0 0 4px var(--color-bg-surface);
}
```

---

## Density Modes

| Mode | Spacing Multiplier | Use Case |
|---|---|---|
| `compact` (default) | 1.0x | Professional, maximum content |
| `comfortable` | 1.25x | Accessibility, touch, readability |

### Implementation

```css
:root {
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
}

[data-density="comfortable"] {
  --space-1: 5px;
  --space-2: 10px;
  --space-3: 15px;
  --space-4: 20px;
  --space-6: 30px;
  --space-8: 40px;
  --space-12: 60px;
  
  /* Larger touch targets */
  --touch-target-min: 44px;
}
```

---

## Canvas Theme Independence

**Critical**: Canvas object colors (sticky notes, shapes, connectors) are **user data**, not theme-dependent.

```typescript
// Sticky note color is stored in item.content.color
// Rendered as inline style, not CSS variable
<StickyNoteNode 
  style={{ 
    backgroundColor: item.content.color, // e.g., '#fff8d6'
    color: 'var(--color-text-primary)'   // Text adapts to theme
  }}
/>
```

### Theme-Affected Canvas Elements

| Element | Theme-Dependent? | Implementation |
|---|---|---|
| Sticky note BG | No (user data) | Inline style |
| Sticky note text | Yes | `var(--color-text-primary)` |
| Shape stroke/fill | No (user data) | Inline style |
| Connector stroke | No (user data) | Inline style |
| Grid lines | Yes | `var(--canvas-grid)` |
| Selection marquee | Yes | `var(--canvas-selection-border)` |
| Transform handles | Yes | `var(--canvas-handle)` |
| Minimap viewport | Yes | `var(--color-accent-subtle)` |

---

## Theme Transition

```css
/* Smooth theme switch (respects reduced motion) */
@media (prefers-reduced-motion: no-preference) {
  :root {
    transition: 
      background-color var(--motion-standard),
      color var(--motion-standard),
      border-color var(--motion-standard),
      box-shadow var(--motion-standard);
  }
  
  * {
    transition: 
      background-color var(--motion-fast),
      color var(--motion-fast),
      border-color var(--motion-fast);
  }
}

/* Instant for reduced motion */
@media (prefers-reduced-motion: reduce) {
  *, :root {
    transition: none !important;
  }
}
```

---

## Persistence

| Setting | Key | Type | Default |
|---|---|---|---|
| Theme mode | `ui.theme` | `light` \| `dark` \| `system` | `system` |
| Density | `ui.density` | `compact` \| `comfortable` | `compact` |
| Accent hue | `ui.accentColor` | `hsl(H, S%, L%)` \| `null` | `null` |

Stored in `settings` table (SQLite) + synced to renderer on startup.

---

## Testing Checklist

| Scenario | Test |
|---|---|
| Light → Dark switch | All tokens update, no flash |
| Dark → Light switch | All tokens update, no flash |
| System preference change | Auto-switches when `system` mode |
| Accent color change | All accent variants update |
| Density change | Spacing updates, layout reflows |
| Reduced motion | Transitions disabled |
| Canvas objects | Colors unchanged, text adapts |
| Export (PNG/SVG/PDF) | Uses current theme for chrome, object colors preserved |
| Restart | Theme persists |

---

## Figma Sync

Tokens exported as Figma variables:
- `color/light/*` and `color/dark/*` collections
- `spacing/*` collection
- `typography/*` collection
- `canvas/*` collection

Designers work in both themes simultaneously.