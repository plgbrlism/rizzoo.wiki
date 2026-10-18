# Getting Started

## 1. Install

See [Installation](Installation.md) for setup options.

## 2. Generate a config file

```sh
rizzoo --init
```

This writes `~/.config/rizzoo/config.toml` with sensible defaults. See [Configuration](Configuration.md) for every option.

## 3. Drop a template in place

Templates live in `~/.config/rizzoo/templates/`. See the [Template Guide](Templating.md) for syntax.

## 4. Run

```sh
rizzoo -i ~/Pictures/wall.jpg -r -o -p
```

- `-i` color source (image)
- `-r` render templates to cache
- `-o` write rendered templates to their configured output paths
- `-p` preview the palette table in the terminal

## Examples

### From a hex color

```sh
rizzoo -c "#7c3aed" -r -o
```

### From a URL

```sh
rizzoo -u "https://example.com/wall.jpg" -r -o
```

### Set your wallpaper

```sh
rizzoo -i ~/Pictures/wall.jpg -w
```

### Auto-reload on change

```sh
rizzoo -i ~/Pictures/wall.jpg -W -r -o
```

### Light mode

```sh
rizzoo -i ~/Pictures/wall.jpg -r -o --mode light
```

### Interactive color picker

```sh
rizzoo -i ~/Pictures/wall.jpg -r -o --open-picker
```

### Dry run (see what would render, write nothing)

```sh
rizzoo -i ~/Pictures/wall.jpg -n -p
```

> `-n`/`--dry-run` skips rendering and linking flags (wallpaper/init).

## Next steps

- Pick a source color automatically with [`-P` / `-e`](CLI-Usage#source-color-picking)
- Blend two schemes with [`--blend-style` and `--blend-ratio`](CLI-Usage#scheme-blending)
- Write your own templates with the [Template Guide](Templating.md)