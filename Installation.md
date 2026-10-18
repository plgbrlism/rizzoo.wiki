# Installation

## From source

```sh
git clone https://github.com/plgbrlism/rizzoo
cd rizzoo
sudo ./install.sh          # build + install to /usr/local/bin
```

Or just build:

```sh
cargo build --release      # binary at target/release/rizzoo
```

## Cargo

```sh
cargo install rizzoo
```

[crates.io/crates/rizzoo](https://crates.io/crates/rizzoo)

## Requirements

- **Rust** 1.86+ (edition 2024) when building from source.
- A C toolchain for the image decoders.

## Image formats

`jpg`, `jpeg`, `png`, `webp`, `bmp`, `gif`, `tiff`, `tif`.

## Platforms

| Platform | Wallpaper |
|----------|-----------|
| Linux (X11, Wayland) | yes |
| macOS | yes (AppleScript) |
| Windows | yes (Win32) |

The wallpaper command is configurable in [`config.toml`](Configuration.md) - bring your own `swaybg`, `hyprpaper`, `feh`, or anything else.
