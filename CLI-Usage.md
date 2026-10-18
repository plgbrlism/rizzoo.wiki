# CLI Reference

```
Usage: rizzoo [OPTIONS]
```

## Color sources

| Flag | Description |
|------|-------------|
| `-i, --image <PATH>` | Image file as the color source |
| `-u, --image-url <URL>` | Image URL as the color source |
| `-c, --color <HEX>` | Hex color, e.g. `#7c3aed` |

Exactly one source. `-i`/`-u` load the image; `-c` skips decoding.

## Source color picking

| Flag | Description |
|------|-------------|
| `-P, --pick <N>` | Take the Nth most optimal source color (`0`–`4`). Conflicts with `--prefer`. |
| `-e, --prefer <MODE>` | Auto-pick by `darkness`, `lightness`, or `saturation`. Needs `-i`/`-u`. Conflicts with `--pick`. |
| `--open-picker` | Interactive picker. Conflicts with `--pick`. |

## Output

| Flag | Description |
|------|-------------|
| `-r, --render` | Render all templates with the generated colors |
| `-o, --output` | Write all rendered templates to their output paths |
| `--output-only <APP>` | Write only the given app's template |
| `-p, --preview [VARIANT]` | Print the palette table (`dark`, `light`, `both`; default `dark`) |
| `-n, --dry-run` | Render but write nothing, and skip wallpaper/init |
| `-q, --silent` | Suppress progress output (errors still print) |
| `-v, --verbose` | Show `info`-level progress |
| `-d, --debug` | Show debug output (adds module paths) |

Progress output is **off by default** - a clean run prints nothing. The palette (`-p`) goes to stdout, progress and errors to stderr, so `rizzoo -q -p | ...` is pipe-safe. Color is emitted only on a TTY and respects `NO_COLOR`.

## Style

| Flag | Description |
|------|-------------|
| `-S, --style <STYLE>` | Material 3 style, default `tonal-spot` |
| `-m, --mode <VARIANT>` | `dark` or `light`; controls which polarity bare `{{ role }}` resolves to |
| `-t, --contrast <LEVEL>` | `standard`, `medium`, or `high` |

Styles: `tonal-spot`, `neutral`, `vibrant`, `expressive`, `rainbow`, `fruit-salad`, `monochrome`, `fidelity`, `content`.

## Scheme blending

| Flag | Description |
|------|-------------|
| `-b, --blend-style <STYLE>` | Blend with a second Material 3 style |
| `--blend-ratio <RATIO>` | Blend ratio `0.1`–`0.9`, default `0.5`. Requires `--blend-style`. |

```sh
rizzoo -i wall.jpg -r -o -b vibrant --blend-ratio 0.3
```

## Wallpaper

| Flag | Description |
|------|-------------|
| `-w, --wallpaper` | Set the rendered image as the desktop wallpaper |
| `-R, --reload-scheme` | Reload the last generated scheme from cache |

`-w` runs the wallpaper *command* configured in [`config.toml`](Configuration#wallpaper).

## Misc

| Flag | Description |
|------|-------------|
| `-W, --watch` | Watch files and re-render on change |
| `--init` | Generate a default `config.toml` (warns if one exists) |
| `--init-overwrite` | Recreate `config.toml` with defaults |
| `-h, --help` | Print help |
| `-V, --version` | Print version |
