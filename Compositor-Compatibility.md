# Compositor Compatibility

**Language:** **English** · [简体中文](Compositor-Compatibility.zh-CN)

Three questions determine what you see: may Seekey read input, can the
window be anchored, and can the compositor render the optical material?
Support for one does not imply the others.

**Input:** Seekey uses Linux evdev/libinput devices, not Wayland keyboard
focus. A readable device alone is not enough: login1 must confirm an active,
local, unlocked session for the same user, and the device must belong to its
seat. The desktop must report locking to login1. Loss of authorization closes
input and clears queued and displayed activity. Neither the compositor patch
nor `input` group membership bypasses this. See [Installation](Installation)
and [Configuration](Configuration).

| Desktop/session | Overlay placement | Bubbles |
|---|---|---|
| Distribution niri | Layer-shell anchoring when available | Flat; ordinary layer-shell does not implement StackLife |
| niri with the optional Seekey port | Same anchoring | StackLife when enabled and supported; otherwise flat |
| Hyprland, Sway, river, Wayfire, labwc or another compositor exposing layer-shell | Layer-shell when available | Flat |
| KDE Plasma on Wayland (KWin) | Supports layer-shell; no window rule normally needed | Flat |
| Stock GNOME on Wayland (Mutter) | Ordinary window; no native layer-shell | Flat |
| X11 | No Wayland layer-shell anchoring | No StackLife |

Layer positioning requires both a working `gtk4-layer-shell` library and a
Wayland session advertising the protocol. Consult [GTK4 Layer Shell
upstream](https://github.com/wmww/gtk4-layer-shell); the current session's
startup message is more useful than the name of a distro package.

The [StackLife on niri guide](StackLife-on-niri) covers the separate private
protocol. High contrast, power saver, disabled optics and fallback windows
keep the flat renderer; Bongo Cat does not request bubble optics.

## `layer-shell` setting

```ini
[general]
# Anchor when available; otherwise let the desktop place a normal window.
layer-shell=auto
```

Or on the command line: `--layer-shell auto|required|off`, or
`--no-layer-shell` (same as `off`).

`required` refuses to start the real overlay without layer-shell instead of
silently opening an ordinary window. It does **not** require or enable glass.
`off` deliberately uses an undecorated window even if anchoring is available.

## When Seekey reports a fallback window

`layer-shell active` means the edge anchors are available. `using fallback
window` gives the reason they are not. In that window, `align` still aligns
the content **within** the window, but `margin`, `margin-horizontal` and a
remembered output do not position the window on screen. The compositor
decides where it goes. For multi-monitor behavior, click-through and
desktop-specific rules, see [Window Position](Window-Position).
