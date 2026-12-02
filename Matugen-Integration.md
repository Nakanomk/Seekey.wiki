# Matugen Integration

**Language:** **English** · [简体中文](Matugen-Integration.zh-CN)

Seekey can follow a wallpaper palette without restarting. It reads the native
JSON exported by [Matugen](https://github.com/InioX/matugen); no template,
Matugen service or wallpaper access by Seekey is required.

## Export a native palette

Save this Bash script and call it with an image path and, optionally, `dark`
or `light` (for example, `bash palette.sh wallpaper.jpg light`). With Matugen
4.2.0, `--dry-run` skips templates, wallpaper changes and commands but still
writes `--json hex` to stdout. This example uses an empty Matugen configuration,
selects a source color without prompting, and omits the image path from JSON.

```bash
#!/usr/bin/env bash
set -eu
image=${1:?Pass an image path}
mode=${2:-dark}
target=${MATUGEN_COLORS:-${XDG_CACHE_HOME:-$HOME/.cache}/matugen/colors.json}
dir=$(dirname -- "$target")
mkdir -p -- "$dir"
tmp=$(mktemp -- "$dir/.colors.XXXXXXXX")
trap 'rm -f -- "$tmp"' EXIT
matugen --config <(printf '[config]\n[templates]\n') --dry-run --json hex \
  --mode "$mode" --source-color-index 0 --include-image-in-json false \
  image "$image" > "$tmp"
mv -fT -- "$tmp" "$target"
```

The temporary file is in the target directory so the final rename is atomic.
A failed export never truncates the previous palette. If you pass `--matugen`
to Seekey, set `target` to that same path.

## Already have a template?

A flat `colors` object with color strings is also valid. For example, a
Matugen template can emit these roles instead of the full native export:

```json
{
  "colors": {
    "primary_container": "{{colors.primary_container.default.hex}}",
    "on_primary_container": "{{colors.on_primary_container.default.hex}}",
    "surface": "{{colors.surface.default.hex}}",
    "on_surface": "{{colors.on_surface.default.hex}}",
    "outline": "{{colors.outline.default.hex}}",
    "outline_variant": "{{colors.outline_variant.default.hex}}"
  }
}
```

Point Seekey at the rendered JSON, not the template text. For a live wallpaper
hook, render to a temporary file in the destination directory and rename it
only on success, as above.

Native v4 JSON nests a `color` string under each scheme (for example,
`colors.surface.default.color`); older native output uses a string directly.
When branches exist, Seekey prefers a non-null `default`. Otherwise it uses
the top-level `mode` (`light`/`dark`), then the boolean `is_dark_mode`, and
finally `dark`. Scheme-first `colors.default`/`colors.<mode>` exports work too.

## Usage

When `colors.json` is available, choose **Use Matugen colors** from the GUI
root menu. The same preset is available as `matugen` in the GUI/TUI theme
picker and with `--theme matugen`.

Set `[general] theme=matugen` for a matched palette. Bubble fill and text use
`primary_container` with `on_primary_container`; if either is absent, Seekey
tries the complete `surface` / `on_surface` pair, then static defaults. Outlines
use `outline` and, for the placeholder, `outline_variant`.

To follow only selected roles, keep another preset and use individual references:

```ini
[style]
foreground=@matugen:on_primary_container
background=@matugen:primary_container@0.94
border-color=@matugen:outline@0.72
placeholder-foreground=@matugen:on_primary_container
```

The `@matugen:<role>` syntax is resolved to the hex value from matugen's
`colors.json`. The optional `@<float>` suffix wraps the result in
`alpha(<hex>, <float>)`:

```text
@matugen:surface         → #1a1a1a
@matugen:surface@0.86    → alpha(#1a1a1a, 0.86)
@matugen:missing_key     → static theme fallback before rendering
```

An unknown role is left unresolved by the parser. Before rendering, Seekey
replaces unresolved color references with the active theme's static fallback,
so malformed or incomplete palettes cannot produce invalid GTK CSS.

GUI/TUI saves preserve the original `@matugen:` references rather than writing
the currently resolved hex values. This remains true if `colors.json` changes
while an editor is open or the configuration is saved to a new path. A color
changed manually in the editor is intentionally saved as a static override.

## Where seekey looks for `colors.json`

Seekey selects **one path**, not the first existing file:

1. The command-line `--matugen PATH`.
2. Otherwise, nonempty `MATUGEN_COLORS`.
3. Otherwise, `matugen/colors.json` under nonempty `XDG_CACHE_HOME`, or under
   `~/.cache` if that variable is unset or empty. A missing XDG file does
   **not** trigger a second search in `~/.cache`.

The explicit CLI path is also forwarded to GUI/TUI previews and to an overlay
started with **Start key overlay** in the GUI.

## Reload after a wallpaper change

In bubbles mode, the running overlay and its synthetic preview watch the
selected file when using the Matugen preset or `@matugen:` references.
Replacing it with a valid palette recolors existing flat or optical bubbles
in place. A failed reload keeps the last valid colors; literal overrides
stay fixed. You don't need to stop the overlay or relaunch it from your hook.

## If the JSON can't be loaded

A missing implicit palette is silent; a malformed implicit palette produces
a warning. Seekey uses static fallback colors at startup in either case. An
unusable explicit `--matugen PATH` instead fails normal startup. Matugen
itself need not be installed to read an existing palette. See
[Themes and Icons](Themes-and-Icons) for the fill/outline switch.
