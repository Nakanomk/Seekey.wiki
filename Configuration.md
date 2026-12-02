# Configuration

**Language:** **English** · [简体中文](Configuration.zh-CN)

Seekey reads a single INI file. Settings can also be overridden on the
command line. Most people only touch a few keys.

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

> Want a one-time XDG bootstrap? `./seekey --init-config --xdg` writes
> `~/.config/seekey/config.ini` once.

## Managing the config file

```sh
./seekey --print-config         # show the effective configuration + its source
./seekey --config seekey.ini.example --validate-config
./seekey --init-config          # create ./seekey.ini with current settings
./seekey --init-config --force  # overwrite an existing file
./seekey --init-config --xdg    # bootstrap ~/.config/seekey/config.ini once
./seekey --config-tui           # edit interactively in the terminal
./seekey --config-gui           # edit in the graphical menu
```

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
| `--debug-input` | Log input discovery and permitted events to stderr; not needed to check a config |
| `--duration <ms>` | Bubble visible time (100–10000) |
| `--typing-idle <ms>` | Pause that ends a typing group (100–5000) |
| `--typing-display full\|masked\|off` | Control whether ordinary typed text is shown |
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
| `--show-mouse` / `--no-mouse` | Show mouse clicks/scroll |
| `-V`, `--version` | Print version |
| `-h`, `--help` | Print help |

## The common settings (most users only need these)

```ini
[general]
duration-ms=1200
typing-idle-ms=650
# full, masked, or off
typing-display=full
fade-ms=180
# Example margin; built-in default is 0.
margin=96
margin-horizontal=0
max-items=5
layer-shell=auto
theme=default
merge-repeats=true
merge-modifiers=true
show-mouse=false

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

## How key bubbles are grouped

In bubble mode:

- **`merge-repeats`** — pressing the same combo repeatedly stacks into one
  bubble with a counter: `[ Ctrl+C ]` → `[ Ctrl+C x3 ]` instead of three
  separate bubbles.
- **`merge-modifiers`** — a modifier-only bubble (`[ Ctrl ]`) gets extended
  in place when you then press a non-modifier, becoming `[ Ctrl+C ]` rather
  than spawning a second bubble.
- **Typing groups** — consecutive character keys are collected into one text
  bubble (`[ hello world ]`). After `typing-idle-ms` with no input, the next
  character starts a new bubble.

Matching mouse presses and scrolls in one direction can also merge: the counter and lifetime update, while a different button, direction or key starts a new group. Wheels count detents; touchpad and high-resolution-only scrolling count displayed pulses. Pointer movement and kernel key autorepeat are not new presses. Grouped text uses a built-in US evdev map, not the final text from your layout or IME.

## Bongo Cat

Select `visual-mode=bongocat` under `[general]`. Its embedded keyboard has 105 physical positions (104 plus the extra ISO key) with fixed US legends. Each held key stays lit until release. Each paw follows the most recent still-held key on its side, falls back to the previous held key, then lifts when none remain; a repeat does not retarget a paw. A/S/D/F use the left paw; J/K/L, Space, navigation and numpad use the right. Mouse input belongs to bubbles; media and other keys without a cap do not acquire a cat position.

`[style] bongo-height` defaults to 120 logical pixels; 360–480 makes the legends easier to read. The [embedded artwork and source credits](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/SOURCE.json) ship with Seekey.

## Typed-text privacy

`typing-display` controls ordinary character input without hiding shortcuts:

- `full` keeps the current grouped text behavior.
- `masked` displays one fixed `<Some Characters>` bubble for a typing burst.
  Its text never grows, so the overlay does not reveal character count.
- `off` creates no bubble for ordinary characters. Shortcuts such as
  `Ctrl+C`, modifiers, arrows, Enter, and other non-text keys remain visible.

In `masked` and `off`, text-producing AltGr and ambiguous Ctrl+Alt chords, the extra ISO key and numpad characters are protected too. Neither debug output nor cat highlights/paw movement should reveal those characters. An explicit shortcut or non-text action can still show that you are active. **Stop the overlay** when even that activity must not be visible.

Privacy mode controls what an authorized reader may display, not which devices it may open. A device ACL is not enough: login1 must identify an active, unlocked local session for the same user, and the device must match its seat. Losing authorization closes the readers and clears the input queue, displayed content and cat state. The desktop must report locking to login1. Seekey cannot recognize password fields or an unreported lock.

## When changes take effect

Unsaved appearance edits drive only the input-free sample child. If the real overlay is already open, the sample is suppressed. Save and restart the real overlay to apply general settings. Two exceptions: a watched Matugen theme/reference follows valid palette replacements, and **editor Save** can tighten privacy on a running overlay, even with a different config path. A failed palette reload keeps the last valid colors; literal color overrides do not follow it.

Read the save feedback in two parts: **Saved / Not saved** refers to disk, while **Live typing** reports acknowledgement by the running overlay. A failed write may still have tightened it. If privacy is unconfirmed, stop the overlay before sensitive use; restart with the intended saved config. Live changes only go from `full` toward `masked` or `off`, never the other way. A menu-launched overlay uses the stricter of the menu's effective mode and the file.

## File format notes

- Put `#` comments on their own lines. No inline comments. Write `[icons]` glyph values without surrounding quotes.
- Sections are `[general]`, `[style]`, `[icons]`.
- Boolean values are `true` / `false`.
- Colors accept GTK CSS: `#rrggbb`, named CSS colors, or `alpha(#rrggbb, 0.86)`.
- Any color field can use `@matugen:<role>` — see [[Matugen Integration]].

## Missing, old, and malformed files

- A missing implicit project file or selected XDG file uses defaults on startup. A missing explicit `--config` file is only a destination for initialization or editor save, not a valid file to run, print, or validate.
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
