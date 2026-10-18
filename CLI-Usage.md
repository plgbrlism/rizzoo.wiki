# CLI Reference

```
Usage: rizzoo [OPTIONS]
```

## Color sources

| Flag | Description |
|------|-------------|
| `-i, --image <PATH>` | Image file to use as the color source |
| `-u, --image-url <URL>` | URL of an image to use as the color source |
| `-c, --color <HEX>` | A hex color to use as the color source (`#7c3aed`) |

Exactly one color source is expected. `-i` and `-u` download/load the image; `-c` skips image decoding entirely.

## Source color picking

| Flag | Description |
|------|-------------|
| `-P, --pick <N>` | Explicitly choose the Nth most optimal source color (`0`–`4`). Conflicts with `--prefer`. |
| `-e, --prefer <MODE>` | Auto-pick the source color based on `darkness`, `lightness`, or `saturation`. Requires `-i`/`-u`. Conflicts with `--pick`. |
| `--open-picker` | Open the interactive color picker. Conflicts with `--pick`. |

## Output

| Flag | Description |
|------|-------------|
| `-r, --render` | Render all templates with the generated colors |
| `-o, --output` | Write all rendered templates to their configured output paths |
| `--output-only <APP>` | Write only the given app's template to its output path |
| `-p, --preview [VARIANT]` | Print the palette table (`dark`, `light`, or `both`). Default `dark`. Combine with `-q` for a bare, script-friendly table. |
| `-n, --dry-run` | Render but skip writing and linking flags (wallpaper/init) |
| `-q, --silent` | Suppress all progress output (errors still print) |
| `-v, --verbose` | Show progress output (`info`-level step lines) |
| `-d, --debug` | Show debug output (adds module paths) |

Templates are cached after render; `-o` writes them to disk.

Progress output is **off by default** — a clean run prints nothing. Use `-v` to see
the per-step log and `-d` for debug detail. Data (the `-p` palette) goes to stdout,
progress and errors go to stderr, so `rizzoo -q -p | ...` stays pipe-safe. Color is
emitted only on a TTY and respects [`NO_COLOR`](https://no-color.org).

## Style

| Flag | Description |
|------|-------------|
| `-S, --style <STYLE>` | Material 3 style. Default `tonal-spot`. |
| `-m, --mode <VARIANT>` | Theme variant for template rendering: `dark` or `light`. Default `dark`. Controls which polarity bare `{{ role }}` vars resolve to. |
| `-t, --contrast <LEVEL>` | Contrast level: `standard`, `medium`, `high`. Default `standard`. |

Available styles:

```
tonal-spot, neutral, vibrant, expressive, rainbow,
fruit-salad, monochrome, fidelity, content
```

## Scheme blending

| Flag | Description |
|------|-------------|
| `-b, --blend-style <STYLE>` | Blend with a second Material 3 style |
| `--blend-ratio <RATIO>` | Blend ratio `0.1`–`0.9`. Default `0.5`. |

`--blend-ratio` requires `--blend-style`. Roll twice with the same source how you want it blended.

```sh
rizzoo -i wall.jpg -r -o -b vibrant --blend-ratio 0.3
```

## Wallpaper

| Flag | Description |
|------|-------------|
| `-w, --wallpaper` | Set the rendered image as the desktop wallpaper |
| `-R, --reload-scheme` | Reload the last generated color scheme from cache |

The wallpaper *command* is configured in [`config.toml`](Configuration#wallpaper) - `-w` runs it.

## Misc

| Flag | Description |
|------|-------------|
| `-W, --watch` | Watch relevant files and re-render on change |
| `--init` | Generate a default `config.toml` (warns if it exists) |
| `--init-overwrite` | Recreate `config.toml` with defaults |
| `-h, --help` | Print help |
| `-V, --version` | Print version |

## Full output of `rizzoo --help`

```
Usage: rizzoo [OPTIONS]

Options:
  -i, --image <PATH>         image file / path as the color source
  -u, --image-url <URL>      url of an image to use as the color source
  -c, --color <HEX>          hex color to use as the color source
  -P, --pick <N>             explicitly choose the most optimal source color 0-4
  -e, --prefer <MODE>        auto-pick the source color by darkness, lightness, or saturation [possible values: darkness, lightness, saturation]
      --open-picker          open the interactive color picker
  -r, --render               fill template files with colors
  -o, --output               write all processed templates to output
      --output-only <APP>    write specific processed template to output
  -p, --preview [<VARIANT>]  print palette table [possible values: dark, light, both]
  -n, --dry-run              render but skip writing or updating files anywhere
  -m, --mode <VARIANT>       theme variant for template rendering [possible values: dark, light]
  -q, --silent               suppress process outputs
  -v, --verbose              show progress output
  -d, --debug                show debug output
  -S, --style <STYLE>        choose a Material 3 style [default: tonal-spot] [possible values: tonal-spot, neutral, vibrant, expressive, rainbow, fruit-salad, monochrome, fidelity, content]
  -t, --contrast <LEVEL>     choose color contrast levels [default: standard] [possible values: standard, medium, high]
  -b, --blend-style <STYLE>  blend with a second Material 3 style [possible values: tonal-spot, neutral, vibrant, expressive, rainbow, fruit-salad, monochrome, fidelity, content]
      --blend-ratio <RATIO>  blend ratio 0.1 – 0.9 (requires --blend-style) [default: 0.5]
  -w, --wallpaper            set as desktop wallpaper
  -R, --reload-scheme        reload last generated color scheme
  -W, --watch                watch relevant files and re-render on change
      --init                 generate a default configuration file ( warns if already existing )
      --init-overwrite       overwrite configuration file with defaults
  -h, --help                 Print help
  -V, --version              Print version
```
