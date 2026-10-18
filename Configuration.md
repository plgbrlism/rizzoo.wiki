# Configuration

`rizzoo` reads `~/.config/rizzoo/config.toml`. Run `rizzoo --init` to generate it, or `rizzoo --init-overwrite` to reset it.

Everything is commented out by default - uncomment only what you want to override. Bare keys map to the same flags as the CLI ([CLI Reference](CLI-Usage.md)).

```toml
# ~/.config/rizzoo/config.toml
# style = "tonal-spot"
# mode = "dark"
# contrast = "standard"
# pick = 0
# prefer = "darkness"

# [wallpaper]
# set = false
# command = "swaybg -i {{ image }} -m fill"

# [custom_colors]
# accent = { color = "#e06c75", blend = true }

# [alacritty]
# template = "alacritty.tmpl"
# output   = "~/.config/alacritty/colors.toml"
# post_hook = "pkill -SIGUSR1 alacritty"
```

## General options

| Key | Values | Default |
|-----|--------|---------|
| `style` | a Material 3 style (see CLI Reference) | `tonal-spot` |
| `mode` | `dark`, `light` | `dark` |
| `contrast` | `standard`, `medium`, `high` | `standard` |
| `pick` | `0`–`4` | - |
| `prefer` | `darkness`, `lightness`, `saturation` | - |

`pick` and `prefer` are mutually exclusive.

## `[wallpaper]`

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `set` | bool | `false` | Set the wallpaper on render |
| `command` | string | `"swaybg -i {{ image }} -m fill"` | `{{ image }}` is replaced with the wallpaper path |

## `[custom_colors]`

Expose extra colors to templates as `{{ custom_<name> }}`.

| Key | Type | Notes |
|-----|------|-------|
| `color` | hex string | The color to expose |
| `blend` | bool | If `true`, blend it with the scheme |

```toml
[custom_colors]
accent    = { color = "#e06c75", blend = true }
highlight = { color = "#61afef" }
```

## Template entries

Each app gets its own table; the key is the app name used with `--output-only <APP>`.

| Key | Type | Notes |
|-----|------|-------|
| `template` | string | Filename inside `~/.config/rizzoo/templates/` |
| `output` | string | Where to write the rendered template (`~` is expanded) |
| `post_hook` | string | Shell command run after writing |
| `enabled` | bool | Set `false` to skip the entry |

```toml
[alacritty]
template  = "colors-alacritty.toml"
output    = "~/.config/alacritty/colors.toml"
post_hook = "pkill -SIGUSR1 alacritty"

[some_app]
template = "app.tmpl"
output   = "~/.config/some_app/config"
enabled  = false
```

Templates live in `~/.config/rizzoo/templates/`; reference a file there by its basename.

## CLI precedence

Command-line flags override `config.toml`. `--init` warns and skips if the file exists; use `--init-overwrite` to force it.
