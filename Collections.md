# Templates Collection

A growing collection of rizzoo templates across terminals, window managers, launchers, bars, browsers, plus the post-hook reload scripts that go with them. Being wrinkle-tested against real setups - expect them here once stable.

## Categories

- **Terminals** - alacritty, kitty, wezterm, foot
- **Window managers** - hyprland, sway, i3
- **Launchers** - rofi, wofi, fuzzel
- **Bars** - waybar, eww, polybar
- **Browsers** - userCSS themes (Stylus)
- **Apps** - editor and shell color schemes
- **Post-hooks** - per-app reload scripts

## Anatomy of one template

A template is a file in `~/.config/rizzoo/templates/` using the [template syntax](Templating.md), referenced by a [config entry](Configuration#template-entries):

```toml
[kitty]
template  = "kitty.conf"
output    = "~/.config/kitty/colors.conf"
post_hook = "kill -SIGUSR1 $(pgrep kitty)"
```

```conf
# ~/.config/rizzoo/templates/kitty.conf
background {{ background }}
foreground {{ on_background }}
color0  {{ primary:hex_raw }}
color1  {{ on_primary:hex_raw }}
```

## Writing your own

- [Template Guide](Templating.md) - variables, filters, conditionals
- [Filter Reference](Filters.md) - all color transforms
- [Configuration](Configuration.md) - output paths and post-hooks
