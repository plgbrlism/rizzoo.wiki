# rizzoo

**Cross-platform Material 3 Expressive color generation.**

Generate Material 3 palettes from any image, URL, or hex color, then render them into your dotfiles with a template engine. Pronounced *rihz-oo*.

## Features

- **Material 3 Expressive** - palettes from any image, URL, or hex color.
- **Source Color Picking** - pick the preferred candidate (`-P`, `-e`, `--open-picker`).
- **Scheme Blending** - mix two Material 3 styles at a custom ratio.
- **21 Color Filters** - `hex_raw`, `rgb`, `hsl`, `lighten`, `darken`, `blend`, `harmonize`, `ensure_contrast`, and more, chainable with `:`.
- **Templating & Configuration** - templates, output paths, post hooks, and options in `config.toml`.
- **Wallpaper Wrappers** - Windows, macOS, X11, Wayland.
- **Caching** - identical images never regenerate.
- **Live Reload** - watch and re-render on change.

## Quick Install

```sh
cargo install rizzoo
```

## Quick Usage

```sh
# from an image
rizzoo -i ~/Pictures/wall.jpg -r -o -p

# from a hex color
rizzoo -c "#7c3aed" -r -o

# from a URL
rizzoo -u "https://example.com/wall.jpg" -r -o

# first run? generate a config file
rizzoo --init
```

## Documentation

- [Getting Started](Getting-Started.md) - install, first run, examples
- [Configuration](Configuration.md) - `config.toml` options
- [CLI Reference](CLI-Usage.md) - every flag
- [Template Guide](Templating.md) - syntax, variables, conditionals
- [Filter Reference](Filters.md) - all filters
- [Templates Collection](Collections.md) - prebuilt templates
- [Troubleshooting](Troubleshooting.md) - known issues
