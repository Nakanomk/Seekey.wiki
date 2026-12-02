# Window Position

**Language:** **English** · [简体中文](Window-Position.zh-CN)

How seekey decides where to appear, how it remembers your monitor, how
click-through works, and the limits of desktop-controlled window placement.

## Layer-shell: fixed by config

On layer-shell compositors (including niri / Hyprland / Sway / KDE Plasma on
Wayland), with `gtk4-layer-shell` available, position is determined by three keys:

- `style.align` — anchor on the left, center horizontally, or anchor on the right
- `general.margin` — bottom margin in pixels
- `general.margin-horizontal` — left/right margin (ignored when `align=center`)

```ini
[style]
align=right
[general]
margin=96
margin-horizontal=0
```

This example places the overlay at the bottom right, 96 logical pixels above
the bottom edge. The built-in bottom margin is **0**, not 96. See
[Compositor Compatibility](Compositor-Compatibility) for anchoring support.

Check the startup output before changing these settings. `layer-shell active`
means edge anchoring is available; `using fallback window` means the desktop
controls placement instead. `--layer-shell required` refuses normal overlay
startup if layer-shell is unavailable, rather than silently falling back.

## Multi-monitor: persisted across sessions

When layer-shell is active, Seekey tries to restore the connector name (for
example, `DP-1`) from `$XDG_STATE_HOME/seekey/window.ini`, normally
`~/.local/state/seekey/window.ini`. If the saved connector is absent at
startup, Seekey reports it and lets the compositor choose an output. This
is **not** a promise to choose the focused monitor.

The real overlay tries to save the connector during startup and shutdown if
GTK can identify the monitor at its surface. This is best-effort state, not a
guarantee after a crash or output change. A synthetic preview does not write it.

To forget only the saved connector, press `W` in the [TUI Editor](TUI-Editor).
This preserves the desktop-launch preference in the same state file. It does
not move a running window or pick a monitor for you.

## Click-through

Seekey is purely a visual overlay. The window sets an **empty input region**
on its `GdkSurface`, so all pointer events pass through to whatever is behind
it:

- Click the dock / taskbar / window controls underneath the bubbles — nothing
  intercepts the click.
- Mouse hover, focus, and drag of underlying apps are unaffected.
- Capturing keyboard activity does not require keyboard focus. In layer-shell
  mode Seekey requests no keyboard interaction.

This works the same in layer-shell mode and in fallback mode.

## Pinning the window on GNOME / KDE (fallback mode)

Use this section only when the startup log reports fallback mode. `align` still
aligns content inside the ordinary window; it cannot anchor the window to
an output. Neither margin setting positions it. Seekey uses the Wayland app
id `dev.seekey`; match the identifier actually reported by the compositor.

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

### Sway / Hyprland

Prefer layer-shell for a bottom-edge overlay. If you intentionally disable
it, floating, workspace pinning and screen coordinates are separate window
manager policies. A floating rule alone does not place the window. Follow
the rules for your installed release: [Sway command reference](https://github.com/swaywm/sway/blob/master/sway/sway.5.scd)
or [Hyprland Window Rules](https://wiki.hypr.land/configuring/core/rules/window-rules/)
(select your version in the wiki).
