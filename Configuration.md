# Configuration

rizzoo reads `~/.config/rizzoo/config.toml`. Run `rizzoo --init` to generate the default file, or `rizzoo --init-overwrite` to reset it.

Everything is commented out by default - uncomment only what you want to override. Bare scalars map to the same flags as the CLI (see [CLI Reference](CLI-Usage.md)).

## Default file

```toml
# ~/.config/rizzoo/config.toml
# See `rizzoo --help` for all available flags and values.
# Uncomment and edit only what you want to override.

# style = "tonal-spot"
# mode = "dark"
# contrast = "standard"
# pick = 0
# prefer = "darkness"

# [wallpaper]
# set = false
# command = "swaybg -i {{ image }} -m fill"

# [custom_colors]
# accent    = { color = "#e06c75", blend = true }
# highlight = { color = "#61afef" }

# [alacritty]
# template = "alacritty.tmpl"
# output   = "~/.config/alacritty/colors.toml"
# post_hook = "pkill -SIGUSR1 alacritty"
```

## General options

| Key | Values | Default | Notes |
|-----|--------|---------|-------|
| `style` | `tonal-spot`, `neutral`, `vibrant`, `expressive`, `rainbow`, `fruit-salad`, `monochrome`, `fidelity`, `content` | `tonal-spot` | Material 3 style |
| `mode` | `dark`, `light` | `dark` | Which polarity bare `{{ role }}` vars and `{{ mode }}` resolve to |
| `contrast` | `standard`, `medium`, `high` | `standard` | Contrast level |
| `pick` | `0`–`4` | - | Explicitly choose a source color |
| `prefer` | `darkness`, `lightness`, `saturation` | - | Auto-pick the source color |

`pick` and `prefer` are mutually exclusive.

## `[wallpaper]`

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `set` | bool | `false` | Set the wallpaper on render |
| `command` | string | `"swaybg -i {{ image }} -m fill"` | Shell command; `{{ image }}` is replaced with the wallpaper path |

## `[custom_colors]`

Define extra colors available in templates as `{{ custom_<name> }}`.

```toml
[custom_colors]
accent    = { color = "#e06c75", blend = true }
highlight = { color = "#61afef" }
```

| Key | Type | Notes |
|-----|------|-------|
| `color` | hex string | The color to expose |
| `blend` | bool | If `true`, the color is blended with the scheme (CAM16-UCS) |

## Template entries

Each app gets its own table. The key becomes the app name (used with `--output-only <APP>`).

| Key | Type | Notes |
|-----|------|-------|
| `template` | string | Filename inside `~/.config/rizzoo/templates/` |
| `output` | string | Path to write the rendered template to (`~` is expanded) |
| `post_hook` | string | Shell command run after the template is written |
| `enabled` | bool | Set `enabled = false` to skip the entry |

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

`post_hook` is a classic use for reloading the app after its config changes (e.g. `SIGUSR1` for alacritty).

## Where templates live

Templates are stored in `~/.config/rizzoo/templates/`. Create a file there and reference its basename in a template entry's `template` key.

## CLI precedence

Command-line flags override `config.toml` values. `rizzoo --init` will warn and skip if the config file already exists - use `--init-overwrite` to force-recreate it.
