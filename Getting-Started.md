# Getting Started

## 1. Install

See [Installation](Installation.md).

## 2. Generate a config file

```sh
rizzoo --init
```

Writes `~/.config/rizzoo/config.toml` with defaults. See [Configuration](Configuration.md).

## 3. Add a template

Templates live in `~/.config/rizzoo/templates/`. See the [Template Guide](Templating.md).

## 4. Run

```sh
rizzoo -i ~/Pictures/wall.jpg -r -o -p
```

- `-i` color source (image)
- `-r` render templates to cache
- `-o` write rendered templates to their output paths
- `-p` preview the palette

## Examples

```sh
# hex color
rizzoo -c "#7c3aed" -r -o

# URL
rizzoo -u "https://example.com/wall.jpg" -r -o

# set the wallpaper
rizzoo -i ~/Pictures/wall.jpg -w

# re-render on change
rizzoo -i ~/Pictures/wall.jpg -W -r -o

# light mode
rizzoo -i ~/Pictures/wall.jpg -r -o --mode light

# interactive color picker
rizzoo -i ~/Pictures/wall.jpg -r -o --open-picker

# dry run (render, write nothing)
rizzoo -i ~/Pictures/wall.jpg -n -p
```

## Next steps

- Auto-pick a source color: [`-P` / `-e`](CLI-Usage#source-color-picking)
- Blend two schemes: [`--blend-style` / `--blend-ratio`](CLI-Usage#scheme-blending)
- Write your own: [Template Guide](Templating.md)
