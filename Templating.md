# Templating

Templates live in `~/.config/rizzoo/templates/` and are referenced by filename in each [config entry](Configuration#template-entries).

- `-r` renders templates to cache
- `-o` writes them to each entry's configured `output` path

The engine is made through Winnow, making it minimal and provides simple color manipulation.

## Syntax

```handlebars
{{ variable }}
{{ variable:filter }}
{{ variable:filter(args) }}
{{ variable:filter1:filter2 }}
```

Variables are surrounded by double braces. Filters follow the variable name after a **colon**, and filters are chainable.

## Variables

Every Material color role is available as a hex string.

| Group | Variables |
|-------|-----------|
| Core roles | `{{ primary }}`, `{{ on_primary }}`, `{{ primary_container }}`, `{{ on_primary_container }}` … `{{ surface }}`, `{{ on_surface }}`, `{{ surface_variant }}`, `{{ outline }}`, `{{ error }}`, `{{ background }}` |
| Theme variants per/ Material token | `{{ primary_dark }}`, `{{ primary_light }}`, `{{ on_primary_dark }}`, `{{ on_primary_light }}` … (both polarities always available, regardless of mode) |
| Mode | `{{ mode }}` — resolves to `"dark"` or `"light"` based on the active render mode |
| Custom colors | `{{ custom_<name> }}` (from `[custom_colors]`, see [Configuration](Configuration#custom_colors)) |
| Wallpaper | `{{ wallpaper }}` |

## Filters

Every Material role is a hex string you can convert. Full reference: [Filter Reference](Filter-Reference.md).

```handlebars
{{ primary:hex_raw }} → BF00FF
{{ on_surface:ensure_contrast(%surface, 4.5) }}
{{ primary:darken(0.1):saturate(0.2):hsl }}
```

A bare `%var` argument resolves to another template variable's value.

## Example Template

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

## Real Usable Example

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

- `%var` arguments are resolved from the template context — use them to reference other colors as filter inputs.
- Filters compose left-to-right: the output of one is the input of the next.
- See the [Templates Collection](https://github.com/plgbrlism/rizzoo/wiki/Collections) for predefined templates across many apps.