# Templates Collection

I've been cooking a well-supported collection of rizzoo templates across apps that are customizable covering terminals, window managers, launchers, bars, browsers, and more, plus the post-hook reload scripts that go with them.

These are currently being tested against real setups; expect them here (or linked from here) once they're stable.

## Categories

<!-- Template files are organized by app category. Fill these in as they land. -->

- **Terminals** — alacritty, kitty, wezterm, foot…
- **Window managers** — hyprland, sway, i3…
- **Launchers** — rofi, wofi, fuzzel…
- **Bars** — waybar, quickshell, polybar…
- **Browsers** — userCSS themes for popular sites (Stylus)
- **Apps** — editor + shell color schemes
- **Post-hooks** — reload scripts that trigger live re-theming per app

## Anatomy of one template

Every template is just a file inside `~/.config/rizzoo/templates/` using the [template syntax](https://github.com/plgbrlism/rizzoo/wiki/Templating), referenced by a [config entry](Configuration#template-entries):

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
...
```

## Writing your own

- [Template Guide](Template-Guide.md) — variables, chaining
- [Filter Reference](Filter-Reference.md) — all available color transforms
- [Configuration](Configuration.md) — wiring templates to output paths & post-hooks