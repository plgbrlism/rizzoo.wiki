# Troubleshooting

Known issues and workarounds. The workaround is listed where one exists.

## AVIF image handling

AVIF wallpapers from a URL are re-downloaded every run, or saved with the wrong extension.

- The download cache only knows `png`, `jpg`, `jpeg`, `webp`, `gif`, `bmp`, so an `.avif` URL is never found in cache.
- The magic-byte detector has no AVIF (`ftyp`) signature, so the file falls back to a `.png` extension.

**Workaround:** use a local `.avif` file with `-i`, or use `png`/`webp` for URL sources.

## `--color` with shorthand hex

`rizzoo -c "#fff"` or `#rrggbbaa` is ignored. Only 6-character hex (`#ffffff`) is accepted.

## Template parse errors are silent

A template that fails to parse renders empty with no error. Check your syntax against the [Template Guide](Templating.md).

## Blend ratio clamps silently in templates

`blend(%color, 0.0)` / `blend(%color, 1.0)` don't reach the ends: the template `blend` filter clamps its ratio to `0.1`–`0.9` without warning. The CLI `--blend-ratio` validates and errors loudly - use it when you need exact ends.

## `ensure_contrast` can miss extreme ratios

The filter walks lightness in 5% steps (up to 20 iterations) rather than a binary search, so edge cases near lightness 0 or 100 may not reach the exact target. Nudge with `lighten`/`darken` afterward, or pick a slightly lower ratio.

## Wallpaper not changing

- Check the wallpaper `command` in [`config.toml`](Configuration#wallpaper) - it must contain `{{ image }}`.
- The swaybg wrapper kills any existing `swaybg` before spawning; if the new spawn fails you're left with no wallpaper. Fix the command and run `-w` again.

## macOS / Windows wallpaper quirks

- **macOS:** paths with backticks or `$()` may break the AppleScript call - keep paths simple.
- **Linux:** detection shells out to `which`; on minimal systems its absence can cause a false "not found".

## Live reload not triggering

`-W`/`--watch` renders on file change. Confirm you passed the flag and that a template entry is configured.
