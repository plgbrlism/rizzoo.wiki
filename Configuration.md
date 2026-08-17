# Configuration

rizzoo reads `~/.config/rizzoo/config.toml`. Run `rizzoo --init` to generate the default file, or `rizzoo --init-overwrite` to reset it.

Everything is commented out by default, uncomment only what you need to use.

## Default file

```toml
# ~/.config/rizzoo/config.toml
# See `rizzoo --help` for all available flags and values.
# Uncomment and edit only what you want to override.

# style = "tonal-spot"
# light = false
# contrast = "standard"
# pick = 0
# prefer = "darkness"

# [wallpaper]
# set = false
# command = "awww img {{ image }} --transition-type random"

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
| `mode` | `dark`, `light` | `dark` | Functions as `mode:` and `{{ role }}` variable |
| `contrast` | `standard`, `medium`, `high` | `standard` | Contrast level |
| `pick` | `0`–`3` | — | Explicitly choose a source color |
| `prefer` | `darkness`, `lightness`, `saturation` | — | Auto-pick the source color |

`pick` and `prefer` are mutually exclusive.

## `[wallpaper]`

| Key | Type | Default | Notes |
|-----|------|---------|-------|
| `set` | bool | `false` | Set the wallpaper on render |
| `command` | string | `"swaybg -i {{ image }} -m fill"` | Shell command; `{{ image }}` is replaced with the wallpaper path |

## `[custom_colors]`

Define your own set of colors to be available for use in templates as `{{ custom_<name> }}`.

```toml
[custom_colors]
accent    = { color = "#e06c75", blend = true }
highlight = { color = "#61afef" }
```

| Key | Type | Notes |
|-----|------|-------|
| `color` | hex string | The color to expose |
| `blend` | bool | If `true`, the color is blended with the material scheme ( via CAM16-UCS ) |

## Template entries

Each app gets its own table. The key becomes the app name (used with `--output-to <APP>`).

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

[ur_random_app]
template = "app.tmpl"
output   = "~/.config/ur_random_app/config"
enabled  = false
```
`enabled` being false means its not going to be processed or skipped.

`post_hook` is used for reloading the app after its config changes (e.g. `SIGUSR1` for alacritty), custom scripts are possible too.

## Where templates live

Templates are stored in `~/.config/rizzoo/templates/`. Create a file there and reference its basename in a template entry's `template` key.

## CLI precedence

Command-line flags override `config.toml` values. `rizzoo --init` will warn and skip if the config file already exists — use `--init-overwrite` to force-recreate it.