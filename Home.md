# rizzoo

**Cross-platform Material 3 Expressive color generation.**

Generate complete Material 3 palettes from any image, URL, or hex color, then render them into your dotfiles through a Winnow-based template engine. Pronounced *rihz-oo*.

## Features

- **Material 3 Expressive** - M3 palettes from any image, URL, or hex color.
- **Source Color Picking** - choose the preferred source color from the most optimal ones (`-P`, `-e`, `--open-picker`).
- **Scheme Blending** - mix two Material 3 styles with a custom ratio.
- **Winnow-based Template Engine** - minimal, simple color manipulation.
- **21 Color Filters** - `hex_raw`, `rgb`, `hsl`, `lighten`, `darken`, `blend`, `harmonize`, `ensure_contrast`, and more - chainable via `:`.
- **Templating & Configuration Files** - define templates, output paths, post hooks, and general configuration in `config.toml`.
- **Cross-platform Wallpaper Wrappers** - Windows, macOS, X11, and Wayland.
- **Caching** - identical images never regenerate.
- **Live Reload** - watch for changes and re-render automatically.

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

- [Getting Started](Getting-Started.md) - installation, first run, and core examples
- [Configuration](Configuration.md) - `config.toml` schema and options
- [CLI Reference](CLI-Usage.md) - every flag, grouped by category
- [Template Guide](Templating.md) - syntax, variables, chaining
- [Filter Reference](Filters.md) - all 21 filters with examples
- [Templates Collection](Collections.md) - prebuilt templates and themes
- [Troubleshooting](Troubleshooting.md) - known issues and workarounds