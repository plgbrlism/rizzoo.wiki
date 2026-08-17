# CLI Usage

```
Usage: rizzoo [OPTIONS]
```

## Color sources

| Flag | Description |
|------|-------------|
| `-i, --image <PATH>` | image file to use as the color source ( folder or directory will use a random image ) |
| `-u, --image-url <URL>` | url of an image to use as the color source |
| `-c, --color <HEX>` |  hex color to use as the color source (`"#7c3aed"`) or `7c3aed`|

Only one color source is expected. `-i` and `-u` download/load the image; `-c` skips image decoding entirely.

## Source color picking

| Flag | Description |
|------|-------------|
| `-P, --pick <N>` | explicitly choose the most optimal source color (`0`–`3`). Conflicts with `--prefer`. |
| `-e, --prefer <MODE>` | auto-pick the source color based on `darkness`, `lightness`, or `saturation`. Requires `-i`/`-u`. Conflicts with `--pick`. |
| `--open-picker` | open the interactive color picker. Conflicts with `--pick`. |

## Output

| Flag | Description |
|------|-------------|
| `-r, --render` | render all templates with the generated colors |
| `-o, --output` | write all rendered templates to their configured output paths |
| `--output-only <APP>` | write only the given app's template to its output path |
| `-p, --preview` | print the palette to the terminal |
| `-n, --dry-run` | render but skip writing or updating anywhere |
| `-q, --silent` | suppress process outputs |

Templates are cached after `render`; `output` writes them.

## Style

| Flag | Description |
|------|-------------|
| `-S, --style <STYLE>` | choose a Material 3 style. Default `tonal-spot`. |
| `-m, --mode <VARIANT>` | theme variant for template rendering: `dark` or `light`. Default `dark`. Functions as `{{ role }}` variable. |
| `-t, --contrast <LEVEL>` | contrast level: `standard`, `medium`, `high`. Default `standard`. |

Available styles:

```
tonal-spot, neutral, vibrant, expressive, rainbow,
fruit-salad, monochrome, fidelity, content
```

## Scheme blending

| Flag | Description |
|------|-------------|
| `-b, --blend-style <STYLE>` | blend with a second Material 3 style |
| `--blend-ratio <RATIO>` | blend ratio `0.1`–`0.9`. Default `0.5`. |

`--blend-ratio` requires `--blend-style`. Roll twice with the same source how you want it blended.

```sh
rizzoo -i wall.webp --preview --blend-style vibrant --blend-ratio 0.3
```

## Wallpaper

| Flag | Description |
|------|-------------|
| `-w, --wallpaper` | set the source image as the desktop wallpaper |
| `-R, --reload-scheme` | reload the last generated color scheme from cache |

The wallpaper *command* is configured in [`config.toml`](Configuration#wallpaper) — `-w` runs it.

## Misc

| Flag | Description |
|------|-------------|
| `-W, --watch` | watch relevant files and re-render on change |
| `--init` | generate a default `config.toml` (warns if it exists) |
| `--init-overwrite` | recreate `config.toml` with defaults |
| `-h, --help` | Print help |
| `-V, --version` | Print version |

## Full output of `rizzoo --help`

```
Options:
  -i, --image <PATH>         image file / path as color source
  -u, --image-url <URL>      url of an image to use as the color source
  -c, --color <HEX>          hex color to use as the color source
  -P, --pick <N>             explicitly choose the most optimal source color 0-3
  -e, --prefer <MODE>        auto-pick the source color based on...
      --open-picker          open the interactive color picker
  -r, --render               fill template files with colors
  -o, --output               write all processed templates to output
      --output-only <APP>    write specific processed template to output
  -p, --preview              print palette table
  -n, --dry-run              render but skip writing or updating files anywhere
  -q, --silent               suppress process outputs
  -S, --style <STYLE>        choose a Material 3 style
  -m, --mode <VARIANT>       theme variant for template rendering
  -t, --contrast <LEVEL>     choose color contrast levels
  -b, --blend-style <STYLE>  blend with a second Material 3 style
      --blend-ratio <RATIO>  blend ratio 0.1 – 0.9 ( requires --blend-style )
  -w, --wallpaper            set as desktop wallpaper
  -R, --reload-scheme        reload last generated color scheme
  -W, --watch                watch relevant files and re-render on change
      --init                 generate a default configuration file ( warns if already existing )
      --init-overwrite       overwrite configuration file with defaults
  -h, --help                 prints me ;)
  -V, --version              print version
```