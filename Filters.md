# Filter Reference

Filters transform a color variable after a colon: `{{ variable:filter }}`. Chain with more colons; arguments go in parentheses. A bare `%var` argument resolves to another template variable.

```handlebars
{{ primary }}                          → #a6ebc3
{{ primary:hex_raw }}                  → a6ebc3
{{ primary:darken(0.1):saturate(0.2):hsl }}
{{ on_surface:ensure_contrast(%surface, 4.5) }}
```

## Format

| Filter | Syntax | Output |
|--------|--------|--------|
| `hex_raw` | `{{ primary:hex_raw }}` | `a6ebc3` (no `#`) |
| `rgb` | `{{ primary:rgb }}` | `rgb(166, 235, 195)` |
| `rgba` | `{{ primary:rgba(0.5) }}` | `rgba(166, 235, 195, 0.5)` |
| `hsl` | `{{ primary:hsl }}` | `hsl(150, 59%, 79%)` |
| `hsla` | `{{ primary:hsla(0.5) }}` | `hsla(150, 59%, 79%, 0.5)` |

## Components

| Filter | Syntax | Output |
|--------|--------|--------|
| `hue` | `{{ primary:hue }}` | `150` |
| `saturation` | `{{ primary:saturation }}` | `59` |
| `lightness` | `{{ primary:lightness }}` | `79` |
| `r` / `g` / `b` | `{{ primary:r }}` | `166` |

## Modifiers

Amounts are fractions (`0.0`–`1.0`).

| Filter | Syntax | Effect |
|--------|--------|--------|
| `lighten` / `darken` | `{{ primary:lighten(0.1) }}` | adjust lightness |
| `saturate` / `desaturate` | `{{ primary:saturate(0.2) }}` | adjust saturation |
| `auto_lightness` | `{{ primary:auto_lightness(0.1) }}` | auto-adjust lightness |
| `invert` | `{{ primary:invert }}` | invert RGB channels |
| `grayscale` | `{{ primary:grayscale }}` | remove saturation |

## Operations

Take a `%var` target and an optional argument.

| Filter | Syntax | Effect |
|--------|--------|--------|
| `blend` | `{{ primary:blend(%secondary, 0.5) }}` | CAM16-UCS blend toward the target; ratio clamped `0.1`–`0.9` |
| `harmonize` | `{{ primary:harmonize(%tertiary) }}` | hue-shift toward the target |
| `ensure_contrast` | `{{ on_surface:ensure_contrast(%surface, 4.5) }}` | adjust lightness for a WCAG contrast ratio (default `4.5`) |

A bare `%name` argument resolves to another variable's value:

```handlebars
{{ on_surface:ensure_contrast(%surface, 4.5) }}
{{ primary:blend(%secondary, 0.5) }}
```

## Chaining

Filters compose left-to-right:

```handlebars
{{ primary:darken(0.1):saturate(0.2):hex_raw }}
{{ on_surface:ensure_contrast(%surface, 4.5):rgba(0.8) }}
```

See the [Template Guide](Templating.md) for syntax and variables.
