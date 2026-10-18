# Template Guide

Templates live in `~/.config/rizzoo/templates/` and are referenced by filename in each [config entry](Configuration#template-entries).

- `-r` renders templates to cache
- `-o` writes them to each entry's `output` path

## Syntax

```handlebars
{{ variable }}
{{ variable:filter }}
{{ variable:filter(args) }}
{{ variable:filter1:filter2 }}        # chained
```

Variables sit inside double braces. Filters follow a **colon** and chain left-to-right.

## Variables

Every Material color role is an available hex string:

| Group | Variables |
|-------|-----------|
| Core roles | `{{ primary }}`, `{{ on_primary }}`, `{{ primary_container }}`, `{{ surface }}`, `{{ on_surface }}`, `{{ surface_variant }}`, `{{ outline }}`, `{{ error }}`, `{{ background }}`, … |
| Polarity suffixes | `{{ primary_dark }}`, `{{ primary_light }}`, `{{ on_primary_dark }}`, … |
| Mode | `{{ mode }}` - `"dark"` or `"light"` |
| Custom colors | `{{ custom_<name> }}` from [`[custom_colors]`](Configuration#custom_colors) |
| Wallpaper | `{{ wallpaper }}` |

Bare `{{ role }}` resolves to the current mode's variant (dark by default, or light with `--mode light`). Suffixed vars (`_dark` / `_light`) always resolve to that polarity. The `*_fixed` error roles currently alias the base error colors.

## Filters

Full reference: [Filter Reference](Filters.md).

```handlebars
{{ primary:hex_raw }}              → a6ebc3
{{ on_surface:ensure_contrast(%surface, 4.5) }}
{{ primary:darken(0.1):saturate(0.2):hsl }}
```

## Conditionals

Ternary expressions for conditional rendering:

```handlebars
{{ condition ? if_true : if_false }}
```

| Condition | Example | True when |
|-----------|---------|-----------|
| equality | `{{ mode == dark ? primary : primary_light }}` | left var equals the right **literal string** |
| truthiness | `{{ custom_accent ? custom_accent : primary }}` | var exists and is non-empty |
| negation | `{{ !custom_accent ? primary : secondary }}` | var is missing or empty |

Branches are variables (with optional filters) or quoted strings:

```handlebars
{{ mode == dark ? "dark" : "light" }}
{{ mode == dark ? primary:hex_raw : secondary }}
{{ custom_accent ? custom_accent : primary }}
```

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

Pair it with a [config entry](Configuration#template-entries), then render only that app:

```sh
rizzoo -i ~/Pictures/wall.jpg -o --output-only alacritty
```

## Notes

- `%var` arguments resolve from the template context.
- `{{ mode }}`, `{{ <role>_dark }}` and `{{ <role>_light }}` are always available.
- Conditional branches must be a variable, filtered variable, or string literal; empty branches render empty.
- The right side of `==` is a **literal string** (`{{ mode == dark }}` compares to `"dark"`, not to a role).
- See the [Templates Collection](Collections.md) for prebuilt examples.
