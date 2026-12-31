# Design Tokens — OnePillar

Version: 1.0
Date: 2026-12-31

---

## Token Structure

```
tokens/
├── color.json
├── typography.json
├── spacing.json
├── border-radius.json
├── shadow.json
├── motion.json
├── z-index.json
├── breakpoints.json
├── canvas.json
└── index.json          # Aggregated for build tools
```

---

## Color Tokens (color.json)

```json
{
  "bg": {
    "canvas": { "light": "#f5f4f2", "dark": "#141418" },
    "surface": { "light": "#ffffff", "dark": "#1c1c24" },
    "raised": { "light": "#faf9f7", "dark": "#242430" },
    "elevated": { "light": "#ffffff", "dark": "#1e1e28" }
  },
  "border": {
    "subtle": { "light": "#e8e6e3", "dark": "#2a2a38" },
    "default": { "light": "#d4d1cc", "dark": "#3a3a4c" },
    "strong": { "light": "#b8b4ac", "dark": "#5a5a74" }
  },
  "text": {
    "primary": { "light": "#1a1a2e", "dark": "#f0f0f5" },
    "secondary": { "light": "#4a4a6a", "dark": "#b8b8cc" },
    "muted": { "light": "#8a8894", "dark": "#7a7a94" },
    "inverse": { "light": "#ffffff", "dark": "#141418" }
  },
  "accent": {
    "default": { "light": "#0066cc", "dark": "#4d9fff" },
    "hover": { "light": "#0052a3", "dark": "#6eb3ff" },
    "pressed": { "light": "#004080", "dark": "#3380cc" },
    "subtle": { "light": "#e8f0fe", "dark": "#1a3a5c" }
  },
  "semantic": {
    "success": { "default": { "light": "#007a33", "dark": "#4ade80" }, "subtle": { "light": "#e8f5ed", "dark": "#1a3d2a" } },
    "warning": { "default": { "light": "#b85c00", "dark": "#fbbf24" }, "subtle": { "light": "#fff4e8", "dark": "#3d320a" } },
    "error": { "default": { "light": "#c00", "dark": "#f87171" }, "subtle": { "light": "#fdeaea", "dark": "#3d1a1a" } }
  },
  "sticky": {
    "yellow": { "light": "#fff8d6", "dark": "#3d381a" },
    "orange": { "light": "#ffecd6", "dark": "#3d2f1a" },
    "red": { "light": "#ffd6d6", "dark": "#3d1a1a" },
    "pink": { "light": "#ffe6f0", "dark": "#3d1a2a" },
    "purple": { "light": "#f0e6ff", "dark": "#2a1a3d" },
    "blue": { "light": "#d6efff", "dark": "#1a2a3d" },
    "green": { "light": "#e6ffe6", "dark": "#1a3d1a" },
    "gray": { "light": "#f0f0f0", "dark": "#2a2a2a" }
  }
}
```

---

## Typography Tokens (typography.json)

```json
{
  "fontFamily": {
    "sans": "Inter Variable, system-ui, sans-serif",
    "arabic": "Noto Sans Arabic Variable, Noto Sans Arabic, system-ui, sans-serif",
    "mono": "JetBrains Mono Variable, Fira Code, monospace"
  },
  "fontSize": {
    "xs": "0.75rem",
    "sm": "0.875rem",
    "base": "1rem",
    "lg": "1.25rem",
    "xl": "1.5rem",
    "2xl": "2rem",
    "3xl": "3rem"
  },
  "fontWeight": {
    "normal": 400,
    "medium": 500,
    "semibold": 600,
    "bold": 700
  },
  "lineHeight": {
    "tight": 1.2,
    "snug": 1.3,
    "normal": 1.5,
    "relaxed": 1.6,
    "arabic": 1.7
  },
  "letterSpacing": {
    "tight": "-0.02em",
    "normal": "0",
    "wide": "0.02em"
  },
  "textStyles": {
    "caption": { "fontSize": "xs", "lineHeight": "normal", "fontWeight": "normal" },
    "body-sm": { "fontSize": "sm", "lineHeight": "normal", "fontWeight": "normal" },
    "body": { "fontSize": "base", "lineHeight": "relaxed", "fontWeight": "normal" },
    "body-lg": { "fontSize": "lg", "lineHeight": "normal", "fontWeight": "normal" },
    "heading-3": { "fontSize": "xl", "lineHeight": "snug", "fontWeight": "medium" },
    "heading-2": { "fontSize": "2xl", "lineHeight": "snug", "fontWeight": "semibold" },
    "heading-1": { "fontSize": "3xl", "lineHeight": "tight", "fontWeight": "bold" },
    "code": { "fontFamily": "mono", "fontSize": "sm", "lineHeight": "normal" },
    "sticky": { "fontSize": "lg", "lineHeight": "normal", "fontWeight": "normal" }
  }
}
```

---

## Spacing Tokens (spacing.json)

```json
{
  "base": "4px",
  "scale": {
    "1": "4px",
    "2": "8px",
    "3": "12px",
    "4": "16px",
    "6": "24px",
    "8": "32px",
    "12": "48px"
  },
  "density": {
    "compact": 1.0,
    "comfortable": 1.25
  },
  "component": {
    "button": { "paddingX": "3", "paddingY": "2", "gap": "2" },
    "input": { "paddingX": "3", "paddingY": "2" },
    "panel": { "padding": "4" },
    "dialog": { "padding": "6", "gap": "4" },
    "toolbar": { "gap": "1", "padding": "2" },
    "canvas-handle": { "size": "2" }
  }
}
```

---

## Border Radius Tokens (border-radius.json)

```json
{
  "none": "0px",
  "sm": "4px",
  "md": "8px",
  "lg": "12px",
  "full": "9999px",
  "component": {
    "button": "sm",
    "input": "sm",
    "panel": "md",
    "dialog": "md",
    "tooltip": "sm",
    "badge": "full",
    "canvas-object": "none"
  }
}
```

---

## Shadow Tokens (shadow.json)

```json
{
  "none": "none",
  "surface": {
    "light": "0 1px 2px rgba(0,0,0,0.04)",
    "dark": "0 1px 2px rgba(0,0,0,0.3)"
  },
  "elevated": {
    "light": "0 4px 12px rgba(0,0,0,0.08)",
    "dark": "0 4px 12px rgba(0,0,0,0.4)"
  },
  "floating": {
    "light": "0 8px 24px rgba(0,0,0,0.12)",
    "dark": "0 8px 24px rgba(0,0,0,0.5)"
  },
  "focus": {
    "light": "0 0 0 2px #0066cc, 0 0 0 4px #ffffff",
    "dark": "0 0 0 2px #4d9fff, 0 0 0 4px #1c1c24"
  }
}
```

---

## Motion Tokens (motion.json)

```json
{
  "durations": {
    "instant": "0ms",
    "fast": "80ms",
    "standard": "120ms",
    "slow": "200ms",
    "spring": "280ms"
  },
  "easings": {
    "standard": "ease-out",
    "spring": "cubic-bezier(0.34, 1.56, 0.64, 1)"
  },
  "reducedMotion": {
    "durations": {
      "instant": "0ms",
      "fast": "0ms",
      "standard": "0ms",
      "slow": "0ms",
      "spring": "0ms"
    }
  }
}
```

---

## Z-Index Tokens (z-index.json)

```json
{
  "base": 0,
  "ui": 10,
  "sticky": 100,
  "dropdown": 200,
  "tooltip": 300,
  "modal": 400,
  "toast": 500,
  "highest": 1000
}
```

---

## Breakpoints (breakpoints.json)

```json
{
  "mobile": "480px",
  "tablet": "768px",
  "desktop": "1024px",
  "wide": "1440px",
  "ultrawide": "1920px"
}
```

---

## Canvas Tokens (canvas.json)

```json
{
  "grid": {
    "size": 20,
    "color": { "light": "#e8e6e3", "dark": "#2a2a38" },
    "majorColor": { "light": "#d4d1cc", "dark": "#3a3a4c" },
    "majorInterval": 5
  },
  "selection": {
    "fill": { "light": "rgba(0,102,204,0.15)", "dark": "rgba(77,159,255,0.2)" },
    "border": { "light": "#0066cc", "dark": "#4d9fff" }
  },
  "handles": {
    "size": 8,
    "color": { "light": "#0066cc", "dark": "#4d9fff" },
    "border": { "light": "#ffffff", "dark": "#1c1c24" }
  },
  "connector": {
    "default": { "light": "#6a6a8a", "dark": "#8a8aac" },
    "hover": { "light": "#0066cc", "dark": "#4d9fff" },
    "selected": { "light": "#0066cc", "dark": "#4d9fff" },
    "width": 2,
    "arrowheadSize": 10
  },
  "zoom": {
    "min": 0.05,
    "max": 4.0,
    "step": 0.1,
    "fitPadding": 50
  },
  "lod": {
    "thresholds": [1.0, 0.5, 0.25, 0.1, 0.05],
    "levels": ["full", "full", "simplified", "minimal", "culled"]
  }
}
```

---

## Aggregated Index (index.json)

```json
{
  "color": { "$ref": "./color.json" },
  "typography": { "$ref": "./typography.json" },
  "spacing": { "$ref": "./spacing.json" },
  "borderRadius": { "$ref": "./border-radius.json" },
  "shadow": { "$ref": "./shadow.json" },
  "motion": { "$ref": "./motion.json" },
  "zIndex": { "$ref": "./z-index.json" },
  "breakpoints": { "$ref": "./breakpoints.json" },
  "canvas": { "$ref": "./canvas.json" }
}
```

---

## Usage in Code

### CSS Custom Properties (Auto-generated)

```css
/* Generated at build time from tokens */
:root {
  --color-bg-canvas: #f5f4f2;
  --color-bg-surface: #ffffff;
  --color-text-primary: #1a1a2e;
  --color-accent: #0066cc;
  --font-sans: Inter Variable, system-ui, sans-serif;
  --font-arabic: Noto Sans Arabic Variable, system-ui, sans-serif;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --radius-sm: 4px;
  --radius-md: 8px;
  --shadow-surface: 0 1px 2px rgba(0,0,0,0.04);
  --motion-standard: 120ms ease-out;
  --z-modal: 400;
}

[data-theme="dark"] {
  --color-bg-canvas: #141418;
  --color-bg-surface: #1c1c24;
  --color-text-primary: #f0f0f5;
  --color-accent: #4d9fff;
  --shadow-surface: 0 1px 2px rgba(0,0,0,0.3);
  --motion-standard: 120ms ease-out;
}
```

### TypeScript Types (Auto-generated)

```typescript
// packages/ui/src/theme/tokens.ts
export interface ColorTokens {
  bg: { canvas: ThemeValue; surface: ThemeValue; raised: ThemeValue; elevated: ThemeValue };
  border: { subtle: ThemeValue; default: ThemeValue; strong: ThemeValue };
  text: { primary: ThemeValue; secondary: ThemeValue; muted: ThemeValue; inverse: ThemeValue };
  accent: { default: ThemeValue; hover: ThemeValue; pressed: ThemeValue; subtle: ThemeValue };
  semantic: { success: SemanticColor; warning: SemanticColor; error: SemanticColor };
  sticky: Record<string, ThemeValue>;
}

export interface TypographyTokens {
  fontFamily: { sans: string; arabic: string; mono: string };
  fontSize: Record<string, string>;
  fontWeight: Record<string, number>;
  lineHeight: Record<string, number>;
  textStyles: Record<string, TextStyle>;
}

export interface SpacingTokens {
  base: string;
  scale: Record<string, string>;
  density: { compact: number; comfortable: number };
  component: Record<string, ComponentSpacing>;
}
```

### React Hook

```typescript
// packages/ui/src/theme/use-tokens.ts
export function useTokens(): DesignTokens {
  const theme = useTheme(); // 'light' | 'dark' | 'system'
  const density = useDensity(); // 'compact' | 'comfortable'
  
  return useMemo(() => ({
    color: resolveColorTokens(theme),
    typography: typographyTokens,
    spacing: resolveSpacingTokens(density),
    // ...
  }), [theme, density]);
}
```

---

## Validation

### Contrast Check (CI)

```typescript
// scripts/validate-tokens.ts
import { contrastRatio } from 'wcag-contrast';

function validateContrast(): void {
  const tokens = loadTokens();
  const checks = [
    { fg: tokens.color.text.primary.light, bg: tokens.color.bg.canvas.light, ratio: 4.5 },
    { fg: tokens.color.text.secondary.light, bg: tokens.color.bg.canvas.light, ratio: 4.5 },
    { fg: tokens.color.accent.default.light, bg: tokens.color.bg.surface.light, ratio: 4.5 },
    { fg: tokens.color.text.primary.dark, bg: tokens.color.bg.canvas.dark, ratio: 4.5 },
    { fg: tokens.color.accent.default.dark, bg: tokens.color.bg.surface.dark, ratio: 4.5 },
    // Sticky note colors on both themes
    ...Object.entries(tokens.color.sticky).flatMap(([name, colors]) => [
      { fg: tokens.color.text.primary.light, bg: colors.light, ratio: 3 },
      { fg: tokens.color.text.primary.dark, bg: colors.dark, ratio: 3 },
    ]),
  ];
  
  for (const check of checks) {
    const actual = contrastRatio(check.fg, check.bg);
    if (actual < check.ratio) {
      throw new Error(`Contrast fail: ${check.fg} on ${check.bg} = ${actual}:1 (need ${check.ratio}:1)`);
    }
  }
}
```

### Token Completeness

- All semantic colors have light/dark
- All component radii mapped
- All motion durations have reduced-motion equivalents
- Canvas tokens cover all render states

---

## Versioning

| Version | Changes |
|---|---|
| 1.0 | Initial release |
| 1.x | Patch: color adjustments, new component tokens |
| 2.0 | Breaking: token structure changes |

Tokens published as `@onepillar/design-tokens` (internal package).