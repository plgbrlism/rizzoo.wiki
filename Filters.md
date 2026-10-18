# Filter Reference

Filters transform a color variable after the colon: `{{ variable:filter }}`. Filters chain with additional colons, and take arguments in parentheses. A bare `%var` argument resolves to another template variable.

```handlebars
{{ primary }}                          → #a6ebc3
{{ primary:hex_raw }}                  → a6ebc3
{{ primary:darken(0.1):saturate(0.2):hsl }}
{{ on_surface:ensure_contrast(%surface, 4.5) }}
{{ primary:blend(%secondary, 0.5) }}
```

## Format conversion

| Filter | Syntax | Output |
|--------|--------|--------|
| `hex_raw` | `{{ primary:hex_raw }}` | `a6ebc3` (no `#`) |
| `rgb` | `{{ primary:rgb }}` | `rgb(166, 235, 195)` |
| `rgba` | `{{ primary:rgba(0.5) }}` | `rgba(166, 235, 195, 0.5)` |
| `hsl` | `{{ primary:hsl }}` | `hsl(150, 59%, 79%)` |
| `hsla` | `{{ primary:hsla(0.5) }}` | `hsla(150, 59%, 79%, 0.5)` |

## Component extraction

| Filter | Syntax | Output |
|--------|--------|--------|
| `hue` | `{{ primary:hue }}` | `150` |
| `saturation` | `{{ primary:saturation }}` | `59` |
| `lightness` | `{{ primary:lightness }}` | `79` |
| `r` / `g` / `b` | `{{ primary:r }}` | `166` |

## Color modifiers

Amounts are fractions (`0.0`–`1.0`).

| Filter | Syntax | Effect |
|--------|--------|--------|
| `lighten` | `{{ primary:lighten(0.1) }}` | increase lightness |
| `darken` | `{{ primary:darken(0.1) }}` | decrease lightness |
| `saturate` | `{{ primary:saturate(0.2) }}` | increase saturation |
| `desaturate` | `{{ primary:desaturate(0.2) }}` | decrease saturation |
| `auto_lightness` | `{{ primary:auto_lightness(0.1) }}` | auto-adjust lightness |

`lighten`/`darken` adjust lightness; `saturate`/`desaturate` adjust saturation.

## Color transforms

| Filter | Syntax | Effect |
|--------|--------|--------|
| `invert` | `{{ primary:invert }}` | invert the RGB channels |
| `grayscale` | `{{ primary:grayscale }}` | remove saturation |

## Color operations

These take a `%var` target plus an optional argument.

| Filter | Syntax | Effect |
|--------|--------|--------|
| `blend` | `{{ primary:blend(%secondary, 0.5) }}` | CAM16-UCS blend toward the target color. Ratio is clamped to `0.1`–`0.9`, default `0.5`. |
| `harmonize` | `{{ primary:harmonize(%tertiary) }}` | hue-shift the color toward the target |
| `ensure_contrast` | `{{ on_surface:ensure_contrast(%surface, 4.5) }}` | adjust lightness for a WCAG contrast ratio against the target (default `4.5`) |

### `%var` arguments

A bare `%name` argument resolves to another template variable's *value* - letting you reference a second color in a filter:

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