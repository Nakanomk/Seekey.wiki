# Window Position

**Language:** **English** · [简体中文](Window-Position.zh-CN)

How seekey decides where to appear, how it remembers your monitor, how
click-through works, and the limits of desktop-controlled window placement.

## Layer-shell: fixed by config

On layer-shell compositors (including niri / Hyprland / Sway / KDE Plasma on
Wayland), with `gtk4-layer-shell` available, position is determined by three keys:

- `style.align` — `left` / `center` / `right` chooses the horizontal edge
- `general.margin` — bottom margin in pixels
- `general.margin-horizontal` — left/right margin (ignored when `align=center`)

```ini
[style]
align=right
[general]
margin=96
margin-horizontal=0
```

These give a reproducible position on a given monitor. On a single-monitor
setup you get a stable position out of the box. See [[Compositor Compatibility]]
for which compositors support layer-shell.

Check the startup output before changing these settings. `layer-shell active`
means edge anchoring is available; `using fallback window` means the desktop
controls placement instead. `--layer-shell required` refuses normal overlay
startup if layer-shell is unavailable, rather than silently falling back.

## Multi-monitor: persisted across sessions

On a multi-monitor setup, seekey remembers which monitor it was on:

- On startup, seekey reads `$XDG_STATE_HOME/seekey/window.ini` (fallback
  `~/.local/state/seekey/window.ini`) and pins the overlay to that monitor
  via `gtk_layer_set_monitor`.
- On shutdown (and after the first surface map, so even a hard-killed process
  leaves state), it writes the current monitor's connector name (e.g.
  `HDMI-A-1`, `DP-1`, `eDP-1`).
- If the saved monitor is no longer connected, seekey silently falls back to
  the focused output, and the next save updates the state.

To forget the saved monitor:

```sh
rm ~/.local/state/seekey/window.ini
```

…or press `W` in the TUI editor (`--config-tui`).

## Click-through

Seekey is purely a visual overlay. The window sets an **empty input region**
on its `GdkSurface`, so all pointer events pass through to whatever is behind
it:

- Click the dock / taskbar / window controls underneath the bubbles — nothing
  intercepts the click.
- Mouse hover, focus, and drag of underlying apps are unaffected.
- Keyboard input is independent: seekey reads it via `libevdev` and never
  claims keyboard focus (the layer-shell keyboard mode is
  `KEYBOARD_MODE_NONE`).

This works the same in layer-shell mode and in fallback mode.

## Pinning the window on GNOME / KDE (fallback mode)

Use this section only when the startup log reports fallback mode. Seekey uses
the Wayland app id `dev.seekey`; match the app id/window class actually reported
by your compositor instead of assuming an X11 class name.

### KDE Plasma (KWin)

KDE Plasma on Wayland supports layer-shell. Prefer `layer-shell=auto` with
`gtk4-layer-shell` installed; normal positioning then uses the settings above.

If you deliberately use fallback mode, open **System Settings → Window
Management → Window Rules** and add a rule for Seekey:

1. Match Seekey's application id/window class.
2. Add a **Position** rule with the desired coordinates. **Apply Initially**
   sets the initial position; **Force** keeps it fixed.
3. Add **Keep Above** or a screen rule if needed.

Use the [KWin rule editor](https://docs.kde.org/stable_kf6/en/kwin/kcontrol/windowspecific/index.html)
rather than replacing `~/.config/kwinrulesrc`, which could discard existing rules.

### GNOME (Mutter)

Stock GNOME on Wayland does not support layer-shell. Seekey's fallback window
cannot request an absolute screen position; changing `align` or margins does
not bypass that limitation.

[Auto Move Windows](https://extensions.gnome.org/extension/16/auto-move-windows/)
assigns applications to **workspaces**, not screen coordinates. It is not a
solution for pinning the overlay to the bottom of a monitor.

Exact placement requires a GNOME Shell extension or another desktop-level tool
that explicitly supports window geometry and is compatible with your Shell
version. Without one, Seekey does not provide fixed-coordinate positioning on
GNOME. There is no supported Seekey `dconf` placement recipe.

### Sway / Hyprland (forcing fallback on a layer-shell compositor)

If you set `layer-shell=off` on a wlroots compositor (e.g. for debugging),
pin the fallback window with the compositor's own rules:

```ini
# sway config
for_window [app_id="dev.seekey"] floating enable
for_window [app_id="dev.seekey"] sticky enable
```

```ini
# hyprland.conf
windowrulev2 = float, class:^(dev\.seekey)$
windowrulev2 = keep-floating, class:^(dev\.seekey)$
```
