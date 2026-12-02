# Configuration Reference

**Language:** **English** · [简体中文](Configuration-Reference.zh-CN)

Defaults are from the [configuration implementation](https://github.com/Nakanomk/Seekey/blob/main/src/config.c); the [commented example](https://github.com/Nakanomk/Seekey/blob/main/seekey.ini.example) is not itself the defaults. Use standalone `#` comments. Booleans are `true` / `false`; colors accept GTK CSS such as `#rrggbb` or `alpha(#rrggbb, 0.86)`.

## `[general]`

### Common

| Key | Type | Range | Default | Meaning |
|---|---|---|---|---|
| `duration-ms` | uint | 100–10000 | `1200` | How long a bubble stays visible (ms) |
| `typing-idle-ms` | uint | 100–5000 | `650` | Pause before the next char starts a new text bubble |
| `typing-display` | choice | `full` / `masked` / `off` | `full` | Show typed text, use a fixed label, or hide character-capable keys. Both private modes protect the `A` in `Ctrl+A`; `Ctrl+F2` can still appear. See [typed-text privacy](Configuration#typed-text-privacy). |
| `visual-mode` | choice | `bubbles` / `bongocat` | `bubbles` | Key bubbles or the fixed physical keyboard and paws |
| `fade-ms` | uint | 0–3000 | `180` | Fade-out length (0 = no fade, instant) |
| `margin` | uint | 0–1000 | `0`* | Bottom margin in layer-shell mode (px) |
| `margin-horizontal` | uint | 0–1000 | `0` | Side margin (ignored when `align=center`) |
| `max-items` | uint | 1–20 | `5` | Max bubbles shown at once; older are trimmed |
| `layer-shell` | choice | `auto` / `required` / `off` | `auto` | Layer-shell mode (see [[Compositor Compatibility]]) |
| `theme` | string | preset name | `default` | Built-in theme (see [[Themes and Icons]]) |
| `merge-repeats` | bool | — | `true` | Stack repeated identical bubbles as "x3" |
| `merge-modifiers` | bool | — | `true` | Extend a modifier-only bubble when more keys arrive |
| `show-mouse` | bool | — | `false` | Show mouse clicks/wheel and touchpad clicks, taps and scrolling as bubbles; pointer motion is ignored |

\* The code default is `0`; `seekey.ini.example` suggests `96` as a sensible
value. Set it to whatever clears your dock / taskbar.

### Window (fallback mode only)

Used for a regular window when layer-shell is unavailable or disabled; KWin Wayland can support layer-shell.

| Key | Type | Range | Default | Meaning |
|---|---|---|---|---|
| `window-width` | uint | 240–3000 | `720` | Fallback window width (px) |
| `window-height` | uint | 80–1000 | `160` | Fallback window height (px) |

## `[style]`

### Layout

| Key | Type | Range | Default | Meaning |
|---|---|---|---|---|
| `align` | choice | `left` / `center` / `right` | `right` | Bubble row alignment |
| `disappear` | choice | `instant` / `fade` | `fade` | Bubble removal animation |
| `spacing` | uint | 0–80 | `7` | Gap between bubbles (px) |
| `overlay-padding` | uint | 0–80 | `12` | Inner padding of the overlay box |
| `bongo-height` | uint | 48–480 | `120` | Cat height in logical pixels (`visual-mode=bongocat`) |
| `key-min-width` | uint | 0–300 | `0` | Min bubble width (0 = content-based) |

### Bubble appearance

| Key | Type | Range | Default | Meaning |
|---|---|---|---|---|
| `liquid-glass` | bool | — | `true` | Request optics for layer-shell bubbles on patched niri. Unavailable capability, high contrast or power saver keeps the flat renderer. See [StackLife on niri](StackLife-on-niri). |
| `swap-accent-edge` | bool | — | `false` | Swap normal/placeholder fills and outlines and the glass tint, not text, saved roles or optical rim lights |
| `key-padding-x` | uint | 0–80 | `14` | Horizontal padding inside a bubble |
| `key-padding-y` | uint | 0–80 | `8` | Vertical padding inside a bubble |
| `key-radius` | `auto` or uint | `auto`, 0–80 | `auto` | Flat bubbles use the same capsule as glass. A number sets a fixed flat radius in pixels; `0` gives square corners. |
| `key-border-width` | uint | 0–20 | `1` | Border thickness |
| `font-family` | string | 1–127 bytes | `inherit` | Bubble font family; `inherit` uses the desktop GTK font |
| `key-font-px` | uint | 8–96 | `20` | Font size |
| `key-font-weight` | uint | 100–1000 | `700` | Font weight (CSS numeric) |
| `typing-max-width` | uint | 0–2000 | `480` | Max width of a typing bubble; longer text gets "…" (0 = no max) |

### Colors (override the theme preset)

Leave a key out (or comment it out) to fall back to the preset.

| Key | Type | Default (`default` theme) | Meaning |
|---|---|---|---|
| `foreground` | color | `#f7f7f2` | Bubble text color |
| `background` | color | `alpha(#111318, 0.86)` | Bubble background |
| `border-color` | color | `alpha(#ffffff, 0.18)` | Bubble border |
| `shadow` | shadow | `0 7px 22px alpha(#000000, 0.30)` | GTK CSS box-shadow |
| `placeholder-text` | string | `Seekey` | Text of the idle placeholder bubble |
| `placeholder-foreground` | color | `alpha(#f7f7f2, 0.74)` | Placeholder text color |
| `placeholder-background` | color | `alpha(#111318, 0.56)` | Placeholder background |
| `placeholder-border-color` | color | `alpha(#ffffff, 0.14)` | Placeholder border |

Any color field may use `@matugen:<role>` or `@matugen:<role>@<alpha>` — see
[[Matugen Integration]].

## `[icons]` (optional)

Use a readable key label or its evdev `KEY_*` alias. Fn-row brightness, volume and media icons depend on the **reported action**; plain F1–F24 are not assigned vendor functions, and firmware-only actions cannot be displayed. Write the replacement without quotes. Removing the overrides restores the built-in glyphs.

```ini
[icons]
Backspace=⌫
Enter=↵
Space=␣
Tab=↹
Esc=⎋
Delete=⌦
Up=⬆
Down=⬇
Left=⬅
Right=➡
Brightness Up=☀
KEY_MUTE=×
```

Up to 64 icon overrides are supported (`SEEKEY_MAX_ICON_OVERRIDES`).

By default, a click draws a mouse with the **left button, right button or
wheel** highlighted. Scrolling draws a directional arrow inside the mouse.
These graphics fit the keyboard bubble's line height without using an icon
font. To use text instead, set `LMB`, `RMB`, `MMB` or
`Scroll↑` / `Scroll↓` / `Scroll←` / `Scroll→` in `[icons]`.

Touchpad clicks and scrolling use the same icons. Seekey recognizes taps in
its own libinput context; it does not read or change the desktop's tap
mappings or natural-scrolling settings.

## Theme presets

| Theme | foreground | background |
|---|---|---|
| `default` | `#f7f7f2` | `alpha(#111318, 0.86)` |
| `light` | `#1a1a2e` | `alpha(#fafafa, 0.90)` |
| `nord` | `#171d27` | `alpha(#88c0d0, 0.94)` |
| `dracula` | `#161220` | `alpha(#bd93f9, 0.94)` |
| `catppuccin` | `#181825` | `alpha(#cba6f7, 0.94)` |
| `monokai` | `#171910` | `alpha(#a6e22e, 0.94)` |
| `matugen` | `@matugen:on_primary_container` | `@matugen:primary_container@0.94` |

Each preset also sets border, shadow, and placeholder colors. See
[[Themes and Icons]] for the full palette and how overrides interact with
presets.
