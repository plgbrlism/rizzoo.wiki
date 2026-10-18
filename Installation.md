# Installation

## From Source (default)

```sh
git clone https://github.com/plgbrlism/rizzoo
cd rizzoo

# build release + install to /usr/local/bin (prefix arg optional)
sudo ./install.sh

# or just build the binary
cargo build --release
```

The binary will be at `target/release/rizzoo`.

## Cargo

```sh
cargo install rizzoo
```

[View on crates.io](https://crates.io/crates/rizzoo)

## Requirements

- **Rust** 1.86 or newer (edition 2024).
- Build tools (CMake / compiler toolchain) needed to compile image decoders.

## Supported Image Formats

`jpg`, `jpeg`, `png`, `webp`, `bmp`, `gif`, `tiff`, `tif`.

## Platforms

| Platform | Window system | Wallpaper support |
|----------|--------------|-------------------|
| Linux    | X11, Wayland | yes |
| macOS    | -            | yes (via AppleScript) |
| Windows  | -            | yes (via Win32) |

The wallpaper command is fully configurable in [`config.toml`](Configuration.md) - bring your own `swaybg`, `hyprpaper`, `feh`, or anything else.