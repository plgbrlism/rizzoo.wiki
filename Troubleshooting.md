# Troubleshooting

Known issues and workarounds. Not all have fixes yet - the workaround is listed where one exists.

## AVIF image handling

**Symptom:** AVIF wallpapers from a URL are re-downloaded on every run, or are saved with the wrong extension.

- The download cache lookup only knows `png`, `jpg`, `jpeg`, `webp`, `gif`, `bmp` - an `.avif` URL image is never found in cache and is re-downloaded each time.
- The magic-byte detector also has no AVIF signature (`ftyp`), so AVIF downloads fall back to a `.png` extension.

**Workaround:** use a local `.avif` file with `-i` from a recent build, or use `png`/`webp` for URL sources.

## `--color` with shorthand hex

**Symptom:** `rizzoo -c "#fff"` or `#rrggbbaa` silently fails / is ignored.

Only 6-character hex (`#ffffff`) is accepted. Use the full form.

## Template parse errors are silent

**Symptom:** a template renders empty output with no error message.

A template file that fails to parse produces an empty render - no error is logged. Double-check your syntax and variables against the [Template Guide](Templating.md).

## Blend ratio clamps silently in templates

**Symptom:** `blend(%color, 0.0)` or `blend(%color, 1.0)` doesn't produce a full/no blend at the ends.

The template-level `blend` filter clamps its ratio to `0.1`–`0.9` without warning. The CLI `--blend-ratio` validates its bound and errors loudly - use that when you need exact ends.

## `ensure_contrast` can miss extreme ratios

**Symptom:** `ensure_contrast(%surface, 7.0)` sometimes still reports a shortfall.

The filter walks lightness in 5% steps (up to 20 iterations) instead of converging with a binary search, so edge cases near lightness 0 or 100 may not reach the exact target.

**Workaround:** nudge with `lighten`/`darken` after `ensure_contrast`, or pick a slightly lower ratio.

## Wallpaper not changing

- Check that the wallpaper `command` in [`config.toml`](Configuration#wallpaper) is correct - `{{ image }}` must be in the command.
- The swaybg wrapper is fire-and-forget: it kills any existing `swaybg` before spawning. If the new spawn fails you're left with no wallpaper - invoke `-w` again after fixing the command.

## macOS / Windows wallpaper quirk

- **macOS:** wallpaper paths with backticks or `$()` may break the AppleScript call. Keep paths simple.
- **Linux:** wallpaper detection shells out to `which`, which isn't POSIX-standard - on minimal systems its absence can cause a false "not found".

## Live reload not triggering

`-W`/`--watch` renders when files change. If nothing happens, confirm you passed the flag and that a template entry is configured so there's something to re-render.