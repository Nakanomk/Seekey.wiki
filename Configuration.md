# Configuration

**Language:** **English** · [简体中文](Configuration.zh-CN)

Want to move the bubbles, switch to Bongo Cat or hide typed text? Start with `seekey --xdg --config-gui` (or `--config-tui` in a terminal). The editor saves a single INI file; you only need to change the settings you care about.

## Where the config comes from

Lookup order (first match wins):

1. `--config <path>` on the command line (highest priority)
2. `--xdg` — `$XDG_CONFIG_HOME/seekey/config.ini`, normally
   `~/.config/seekey/config.ini`
3. `<cwd>/seekey.ini` — a project-local file next to where you run seekey
4. Built-in defaults (no file is read or written)

Selecting `--xdg` selects **that path**, even if it is missing: ordinary startup then uses defaults, not the working-directory file. There is no implicit XDG search. The desktop entry passes `--xdg`; use the same option in autostart to share its settings.

An explicitly supplied `--config` path must already exist for normal runs,
printing, and validation; a typo is reported instead of silently using
defaults. `--init-config`, `--config-gui`, and `--config-tui` may intentionally
target a new path and create it when saved. `--validate-config` also reports an
error when no file was selected.

> Prefer a starter file? Run `seekey --xdg --init-config` to create your desktop config if it doesn't exist yet.

## Managing the config file

Use the same selector as your launcher. For an installed copy:

```sh
seekey --xdg --print-config    # see the effective settings and their source
seekey --xdg --config-gui      # open the desktop settings
seekey --xdg --config-tui      # edit the same file in a terminal
```

From a built source checkout, `./seekey --config seekey.ini.example --validate-config` checks a known file. To create a project-local `./seekey.ini`, use `./seekey --init-config`. Add `--force` to the **Seekey executable's `--init-config` command** only if you intend to overwrite the selected file.

`--print-config` reports the source and, for a file, its path before the effective settings. Neither printing nor validating starts the overlay.

A fully commented sample lives at
[`seekey.ini.example`](https://github.com/Nakanomk/Seekey/blob/main/seekey.ini.example)
in the repo.

## Command-line overrides

Most settings can be set on the command line (these override the file). Run
`./seekey --help` for the full list. The common ones:

| Flag | Effect |
|---|---|
| `--config <path>` | Use this config file |
| `--matugen <path>` | Use this matugen `colors.json` |
| `--xdg` | Use `$XDG_CONFIG_HOME/seekey/config.ini` |
| `--config-gui` / `--config-tui` | Open an editor; preview unsaved changes with synthetic input when no real overlay is visible |
| `--no-layer-shell` | Force fallback window mode |
| `--debug-input` | Log device discovery and events allowed by the current privacy mode; do not use real sensitive input or share those logs |
| `--duration <ms>` | Bubble visible time (100–10000) |
| `--typing-idle <ms>` | Pause that ends a typing group (100–5000) |
| `--typing-display full\|masked\|off` | Show, mask or hide character-capable keys |
| `--visual-mode bubbles\|bongocat` / `--bongo-height <px>` | Select the renderer / set cat height (48–480 logical pixels) |
| `--fade-ms <ms>` | Fade-out duration (0–3000; 0 = instant) |
| `--margin <px>` | Bottom margin |
| `--margin-horizontal <px>` | Side margin (ignored when align=center) |
| `--max-items <n>` | Max bubbles on screen (1–20) |
| `--align left\|center\|right` | Bubble row alignment |
| `--disappear instant\|fade` | Removal animation |
| `--layer-shell auto\|required\|off` | Layer-shell mode |
| `--theme <name>` | Theme preset |
| `--[no-]liquid-glass` | Use the glass or flat bubble face |
| `--[no-]swap-accent-edge` | Exchange or restore the palette's fill and edge roles |
| `--merge-repeats` / `--no-merge-repeats` | Stack repeated keys as "x3" |
| `--merge-modifiers` / `--no-merge-modifiers` | Merge modifier-only bubbles |
| `--show-mouse` / `--no-mouse` | Show or hide mouse and touchpad buttons, taps and scrolling in bubbles |
| `-V`, `--version` | Print version |
| `-h`, `--help` | Print help |

## The common settings (most users only need these)

Try this for right-aligned bubbles that show mouse actions but mask typed keys. In an existing file, edit the corresponding keys rather than adding a second copy of a section.

```ini
[general]
duration-ms=1200
typing-idle-ms=650
typing-display=masked
fade-ms=180
# Example margin; built-in default is 0.
margin=96
margin-horizontal=0
max-items=5
layer-shell=auto
theme=default
merge-repeats=true
merge-modifiers=true
show-mouse=true

[style]
align=right
disappear=fade
key-radius=auto
liquid-glass=true
swap-accent-edge=false
```

For every key, its type, range, and default, see
[[Configuration Reference]]. For colors, themes, and key icons, see
[[Themes and Icons]].

For a recording, also review [typed-text privacy](#typed-text-privacy) before starting the real overlay.

## How key bubbles are grouped

In bubble mode:

- **`merge-repeats`** — pressing the same combo repeatedly stacks into one
  bubble with a counter: `[ Ctrl+F2 ]` → `[ Ctrl+F2 x3 ]` instead of three
  separate bubbles.
- **`merge-modifiers`** — a modifier-only bubble (`[ Ctrl ]`) gets extended
  in place when you then press a non-modifier, becoming `[ Ctrl+F2 ]` rather
  than spawning a second bubble.
- **Typing groups** — in `full` mode, consecutive character keys are collected
  into one text bubble (`[ hello world ]`). After `typing-idle-ms` with no
  input, the next character starts a new bubble.

Matching mouse presses and scrolls in one direction can also merge: the counter and lifetime update, while a different button, direction or key starts a new group. Wheels count detents; touchpad and high-resolution-only scrolling count displayed pulses. Pointer movement and kernel key autorepeat are not new presses. Grouped text uses a built-in US evdev map, not the final text from your layout or IME.

## Bongo Cat

Choose **Bongo Cat** in the editor, or set `visual-mode=bongocat` under `[general]`. The cat uses 105 physical positions (104 plus the extra ISO key) with fixed US legends; the drawing does not follow your layout. Media keys without a matching cap and mouse actions do not have a paw position.

Hold a couple of keys to see how it works: each key stays lit until release. Each paw follows its most recently pressed key that's still held, falls back to an older held key, and lifts when none remain. Autorepeat does not move a paw. A/S/D/F use the left paw; J/K/L, Space, navigation and numpad use the right.

`[style] bongo-height` defaults to 120 logical pixels; 360–480 makes the legends easier to read. The [embedded artwork and source credits](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/SOURCE.json) ship with Seekey.

## Typed-text privacy

Set `typing-display` under `[general]` to choose what viewers can see:

- `full` (default) shows grouped typed text.
- `masked` uses a fixed `<Some Characters>` bubble for a typing burst, without putting the length in the label.
- `off` doesn't show character-capable keys.

In both `masked` and `off`, the `A` in `Ctrl+A` is protected: holding Ctrl, Alt or Super does not make a character key safe to show. The same rule covers text-capable keypad and non-US keys, including the extra ISO key and AltGr typing, and applies to debug output and Bongo Cat highlights and paw positions. Non-text shortcuts such as `Ctrl+F2`, standalone modifiers, navigation keys and mouse actions can still be visible.

Seekey cannot recognize password fields or a lock your desktop doesn't report to login1. **Stop the overlay if no activity may be visible.** For the separate device access and login1/seat checks, see [Installation](Installation).

## When changes take effect

The editor previews unsaved appearance with sample input, and only when no real overlay is open. For most settings, save, then stop and start the real overlay with the same config. Two changes can take effect while it is running:

- **Matugen colors:** watched themes and `@matugen:` references follow valid palette updates. A bad update keeps the last good colors; literal overrides stay fixed.
- **A stricter typing mode:** the overlay watches its config for tightening, and editor **Save** can also request stricter privacy live, even when you edit a different path. Relaxing privacy requires a restart. A menu-launched overlay uses the stricter of the menu's effective mode and the file.

Read both parts of the editor's feedback. **Saved / Not saved** refers to disk; **Live typing** reports what the running overlay acknowledged. A failed write may still have tightened the live overlay. If privacy is unconfirmed, stop the overlay before sensitive use and restart with the intended saved settings.

## File format notes

- Put `#` comments on their own lines. No inline comments. Write `[icons]` glyph values without surrounding quotes.
- Sections are `[general]`, `[style]`, `[icons]`.
- Boolean values are `true` / `false`.
- Colors accept GTK CSS: `#rrggbb`, named CSS colors, or `alpha(#rrggbb, 0.86)`.
- Any color field can use `@matugen:<role>` — see [[Matugen Integration]].

## Missing, old, and malformed files

- Use a regular INI file with no other hard links, not a symlink. A missing project file or selected XDG file uses defaults on startup; a missing explicit `--config` file can only be an initialization or editor save target.
- A missing default Matugen cache is ignored. A path explicitly supplied with
  `--matugen` must exist and contain valid JSON.
- `--theme matugen` is resolved again after CLI parsing, so direct overlay
  launches use generated colors while `--init-config` keeps dynamic
  `@matugen:` references in the saved file.
- Invalid INI syntax, invalid booleans, out-of-range numbers, unknown themes or
  typing-display modes,
  and overlong values fail with a diagnostic instead of being silently
  truncated or converted.
- The 0.2.0 locations `[style] window-width` and `window-height` remain
  accepted. Saving normalizes them to `[general]`.
- Saving through either editor preserves comments, unknown keys, and unchanged
  `@matugen:` references. Theme-derived colors that were absent stay absent, so
  changing `theme` later still takes effect; removed `[icons]` entries do not
  reappear after saving.
- An explicit `--matugen` path is forwarded to the editor preview and to an
  overlay started from the GUI.
