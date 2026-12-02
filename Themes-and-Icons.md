# Themes and Icons

**Language:** **English** · [简体中文](Themes-and-Icons.zh-CN)

## Built-in themes

Set `theme` in `[general]` to one of:

`default` · `light` · `nord` · `dracula` · `catppuccin` · `monokai` · `matugen`

A theme supplies text, fill, outline and shadow for bubbles, plus separate
text, fill and outline for the idle placeholder. Set individual `[style]`
keys to override the preset; omit them to inherit it.

### Bubble material and palette

`key-radius=auto` in `[style]` makes both flat and glass bubbles capsules at
any height. For a fixed **flat** corner radius, set `key-radius` to `0..80`
(use `0` for square corners). The optical lens keeps its capsule shape.

`liquid-glass=true` requests the optical material; it doesn't add blur to a
normal GTK window. Only the patched niri bubbles/layer-shell path can supply
it. Stock niri and other compositors show the flat theme. See
[StackLife on niri](StackLife-on-niri) for requirements and fallbacks.

`swap-accent-edge=true` exchanges fill and outline for normal and placeholder
bubbles at draw time. It changes the tint on glass, not the two rim lights,
text color or stored palette. With the default `false`, the roles are:

| Theme | Accent (fill) | Edge |
|---|---|---|
| `default` / `light` | charcoal / near-white | translucent white / gray |
| `nord` | `#88c0d0` | `#5e81ac` |
| `dracula` | `#bd93f9` | `#6272a4` |
| `catppuccin` | `#cba6f7` | `#7f849c` |
| `monokai` | `#a6e22e` | `#75715e` |
| `matugen` | `primary_container` | `outline` (`outline_variant` on placeholders) |

Matugen uses `on_primary_container` for text. Without the matched container
pair it tries `surface` / `on_surface`, then the default palette.

![Flat capsule bubbles on a test background](https://raw.githubusercontent.com/Nakanomk/Seekey/main/docs/images/bubbles-flat.png)

*Flat rendering with synthetic input on a private test background.*

## Custom colors

Any `[style]` color key accepts GTK CSS color values. `background` controls
the normal key/typing bubble fill; the overlay window itself stays transparent.

```ini
[style]
foreground=#f7f7f2
background=alpha(#111318, 0.86)
border-color=alpha(#ffffff, 0.18)
shadow=0 7px 22px rgba(0, 0, 0, 0.30)
```

Acceptable forms: `#rrggbb`, named CSS colors (`red`, `white`, …), `rgba(...)`,
or `alpha(#rrggbb, 0.86)`. In the TUI, select `background`, press Enter, then
press `c` to type one of these values. For wallpaper-driven colors, use
`@matugen:<role>` (see [Matugen Integration](Matugen-Integration)).

## Custom key icons

In `[icons]`, use a readable key name or its evdev `KEY_*` alias. Values
are literal text: write the glyph itself, without quotes. Up to 64 overrides
are supported.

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
Brightness Up=☀+
KEY_KBDILLUMUP=Kbd+
```

The built-in default labels (used when no override is set) include readable
names like `Backspace`, `Enter`, `Space`, `Tab`, `Esc`, `Delete`, `Caps Lock`,
`Num Lock`, `Page Up`, `Volume Up`, `Super`, `AltGr`, arrows, F-keys,
numpad keys (`Num 7`, `Num +`, …), media keys (`Mute`, `Volume Down`, …),
and edit keys (`Copy`, `Paste`, `Undo`, `Cut`, …). See the
[key names and built-in icons](https://github.com/Nakanomk/Seekey/blob/main/src/keynames.c).

Laptop hotkeys use the action Linux reports: for example, `Volume Up` shows
`♪+`, and `Mic Mute` shows `🎙︎×`. In `[icons]`, use the readable name
(`Brightness Up=SUN+`) or an evdev name (`KEY_KBDILLUMUP=Kbd+`). An explicit
`Fn+F1` event stays `Fn + F1`; ordinary F1–F24 are never assigned a guessed
action. If firmware handles a shortcut without sending a key event, there is
nothing for Seekey to display.

![Examples of reported hotkey actions](https://raw.githubusercontent.com/Nakanomk/Seekey/main/docs/images/fn-shortcuts.png)

*Action icons rendered from synthetic input; this is not a laptop Fn mapping table.*

## Picking a theme from the TUI

In `seekey --config-tui`, select `theme` and press `Enter` to pick a preset.
The editor previews pending appearance changes using synthetic input. Save
and restart the real overlay to use the new preset; this is separate from
live palette-file updates. See [TUI Editor](TUI-Editor).
