# Filter Reference

Filters transform a color variable after the colon: `{{ variable:filter }}`. Filters chain with additional colons, and take arguments in parentheses. A bare `%var` argument resolves to another template variable.

```handlebars
{{ primary }} → #BF00FF
{{ primary:hex_raw }} → BF00FF
{{ primary:darken(0.1):saturate(0.2):hsl }}
{{ on_surface:ensure_contrast(%surface, 4.5) }}
{{ primary:blend(%secondary, 0.5) }}
```

## Format conversion

| Filter | Syntax | Output |
|--------|--------|--------|
| `hex_raw` | `{{ primary:hex_raw }}` | `BF00FF` (no `#`) |
| `rgb` | `{{ primary:rgb }}` | `rgb(191, 0, 255)` |
| `rgba` | `{{ primary:rgba(0.5) }}` | `rgba(191, 0, 255, 0.5)` |
| `hsl` | `{{ primary:hsl }}` | `hsl(285, 100%, 50%)` |
| `hsla` | `{{ primary:hsla(0.5) }}` | `hsla(285, 100%, 50%, 0.5)` |

## Component extraction

| Filter | Syntax | Output |
|--------|--------|--------|
| `hue` | `{{ primary:hue }}` | `285` |
| `saturation` | `{{ primary:saturation }}` | `100` |
| `lightness` | `{{ primary:lightness }}` | `50` |
| `r` / `g` / `b` | `{{ primary:r }}` | `191` |

## Color modifiers

Amounts are decimal percentage (`0.0`–`1.0`).

| Filter | Syntax | Effect |
|--------|--------|--------|
| `lighten` | `{{ primary:lighten(0.1) }}` | increase lightness by 10% |
| `darken` | `{{ primary:darken(0.1) }}` | decrease lightness by 10% |
| `saturate` | `{{ primary:saturate(0.2) }}` | increase saturation by 20% |
| `desaturate` | `{{ primary:desaturate(0.2) }}` | decrease saturation by 20% |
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
| `harmonize` | `{{ primary:harmonize(%tertiary) }}` | hue-shift the color toward the Material style |
| `ensure_contrast` | `{{ on_surface:ensure_contrast(%surface, 4.5) }}` | adjust lightness for a WCAG contrast ratio against the Material style (default `4.5`) |

### `%var` arguments

A bare `%name` argument resolves to another template variable's *value*, letting you reference a second color in a filter:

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

Check [Templating](https://github.com/plgbrlism/rizzoo/wiki/Templating) for syntax and variables.