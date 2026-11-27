# Compositor Compatibility

**Language:** **English** · [简体中文](Compositor-Compatibility.zh-CN)

Seekey reads input via `libevdev` (the kernel evdev interface), **not** the
Wayland keyboard protocol. So input works on any Linux Wayland session as
long as you can read `/dev/input/event*` (see [[Installation]]).

What changes per compositor is the **overlay**: whether seekey can anchor to
an edge and stay put across workspaces (layer-shell), or has to fall back to
a normal window.

## Compatibility table

| Compositor | layer-shell | Fallback | Notes |
|---|:---:|:---:|---|
| niri | ✓ | — | Default test target. Works out of the box. |
| Hyprland | ✓ | — | Full feature set. |
| Sway | ✓ | — | Full feature set. |
| river | ✓ | — | Full feature set. |
| Wayfire | ✓ | — | Full feature set. |
| labwc | ✓ | — | Full feature set. |
| KWinFT (KDE wlroots fork) | ✓ | — | Full feature set. |
| GNOME (mutter) | — | ✓ | No native layer-shell or built-in per-app coordinate rules; see [[Window Position]] for limitations. |
| KDE Plasma (KWin) on Wayland | ✓ | — | Supported by GTK4 Layer Shell; fallback is only needed when unavailable or explicitly disabled. |
| X11 session | — | — | Not supported (this is a Wayland tool). |
| macOS / Windows / BSD | — | — | `libevdev` is Linux-only. |

[GTK4 Layer Shell upstream](https://github.com/wmww/gtk4-layer-shell#supported-desktops)
lists KDE Plasma on Wayland as supported. Runtime availability also depends on
the installed library and configuration; check Seekey's startup log.

## `layer-shell` setting

```ini
[general]
layer-shell=auto       # use layer-shell if available, else fall back (default)
# layer-shell=required # use layer-shell and exit if unavailable
# layer-shell=off      # always use a normal undecorated window
```

Or on the command line: `--layer-shell auto|required|off`, or
`--no-layer-shell` (same as `off`).

`required` is useful if you want seekey to refuse to run rather than appear
as a floating window on a non-layer-shell desktop.

## Fallback mode (unsupported, unavailable or disabled layer-shell)

When layer-shell isn't available, seekey runs as a transparent, undecorated
window and prints a notice to stderr listing the settings that have no effect:

```
seekey: using fallback window: <reason>
seekey: NOTE: layer-shell is not active; the compositor controls window placement.
seekey:       Edge anchoring (style.align / margin / margin-horizontal) and saved monitor selection are unavailable.
seekey:       Check the reason above and the layer-shell setting. Supported compositors also need gtk4-layer-shell.
seekey:       See https://github.com/Nakanomk/Seekey/wiki/Window-Position for details.
```

In fallback mode the compositor controls where the window goes. Fixed placement
requires window rules or tools provided by that desktop; see [[Window Position]]
for supported approaches and GNOME limitations.

## Forcing fallback (for debugging)

Even on a layer-shell compositor you can force the fallback path:

```sh
./seekey --no-layer-shell
# or set layer-shell=off in seekey.ini
```

This is handy for reproducing fallback behaviour or testing the window-rule
setup on a wlroots compositor.
