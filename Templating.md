# Template Guide

Templates live in `~/.config/rizzoo/templates/` and are referenced by filename in each [config entry](Configuration#template-entries).

- `-r` renders templates to cache
- `-o` writes them to each entry's configured `output` path

The engine is Winnow-based - minimal, with clean color manipulation.

## Syntax

```handlebars
{{ variable }}
{{ variable:filter }}
{{ variable:filter(args) }}
{{ variable:filter1:filter2 }}        # chained
```

Variables are surrounded by double braces. Filters follow the variable name after a **colon**, and filters are chainable.

## Variables

Every Material color role is available as a hex string:

| Group | Variables |
|-------|-----------|
| Core roles | `{{ primary }}`, `{{ on_primary }}`, `{{ primary_container }}`, `{{ on_primary_container }}` … `{{ surface }}`, `{{ on_surface }}`, `{{ surface_variant }}`, `{{ outline }}`, `{{ error }}`, `{{ background }}` |
| Polarity suffixes | `{{ primary_dark }}`, `{{ primary_light }}`, `{{ on_primary_dark }}`, `{{ on_primary_light }}` … (both polarities always available, regardless of mode) |
| Mode | `{{ mode }}` - resolves to `"dark"` or `"light"` based on the active render mode |
| Custom colors | `{{ custom_<name> }}` (from `[custom_colors]`, see [Configuration](Configuration#custom_colors)) |
| Wallpaper | `{{ wallpaper }}` |

> Bare `{{ role }}` (no suffix) resolves to the current mode's variant - dark by default, or light when `--mode light` is active. Suffixed vars (`_dark` / `_light`) always resolve to that specific polarity.

> The `*_fixed` error roles currently alias the base error colors (the color library provides no fixed error variants).

## Filters

Every Material role is a hex string you can post-process. Full reference: [Filter Reference](Filters.md).

```handlebars
{{ primary:hex_raw }}              → a6ebc3
{{ on_surface:ensure_contrast(%surface, 4.5) }}
{{ primary:darken(0.1):saturate(0.2):hsl }}
```

A bare `%var` argument resolves to another template variable's value.

## Conditionals

Templates support a ternary expression for conditional rendering:

```handlebars
{{ condition ? if_true : if_false }}
```

The condition determines which branch is evaluated:

| Form | Example | Meaning |
|------|---------|---------|
| `==` (equality) | `{{ mode == dark ? primary : primary_light }}` | true if left var equals the right **literal string** |
| bare var (truthiness) | `{{ custom_accent ? custom_accent : primary }}` | true if var exists and is non-empty |
| `!` (negation) | `{{ !custom_accent ? primary : secondary }}` | true if var is missing or empty |

Branches can be variables (with optional filters) or quoted string literals:

```handlebars
{{ mode == dark ? "dark" : "light" }}                 # string branches
{{ mode == dark ? primary : primary_light }}          # variable branches
{{ mode == dark ? primary:hex_raw : secondary }}      # filter inside a branch
{{ custom_accent ? custom_accent : primary }}         # truthiness fallback
{{ !custom_accent ? primary : secondary }}            # negated truthiness
```

The `{{ mode }}` variable resolves to `"dark"` or `"light"` based on the active render mode, controlled by `--mode` (CLI) or `mode` in [config](Configuration#general-options).

## Example template

```css
/* material.css */
:root {
  --md-sys-color-primary: {{ primary }};
  --md-sys-color-on-primary: {{ on_primary }};
  --md-sys-color-surface: {{ surface }};
  --md-sys-color-on-surface: {{ on_surface }};
  --wallpaper: {{ wallpaper }};
}
```

## Practical example

Pair a template with a [config entry](Configuration#template-entries):

```toml
[alacritty]
template  = "colors-alacritty.toml"
output    = "~/.config/alacritty/colors.toml"
post_hook = "pkill -SIGUSR1 alacritty"
```

Then render and write it:

```sh
rizzoo -i ~/Pictures/wall.jpg -o --output-only alacritty
```

## Notes

- `%var` arguments are resolved from the template context - use them to reference other colors as filter inputs.
- Filters compose left-to-right: the output of one is the input of the next.
- `{{ mode }}` is always set; `{{ primary_dark }}` and `{{ primary_light }}` are always available, regardless of which mode is active.
- Conditional branches must contain a valid expression (variable, filtered variable, or string literal). Empty branches produce empty output.
- The right-hand side of `==` is a **literal string**, not a variable - `{{ mode == dark }}` compares against the string `"dark"`, not against another role.
- See the [Templates Collection](Collections.md) for prebuilt examples across many apps.
