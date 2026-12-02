# Autostart

**Language:** **English** · [简体中文](Autostart.zh-CN)

The installer does not enable autostart. Pick **one** startup mechanism in your actual Wayland session. A boot job or SSH login is not a substitute: live capture requires an active, unlocked local login1 session for the same user and seat, as well as readable devices.

These examples use `--xdg` so the overlay reads the same settings as the
desktop menu (`$XDG_CONFIG_HOME/seekey/config.ini`, normally
`~/.config/seekey/config.ini`). A bare `seekey` instead checks its working directory for `seekey.ini`, then uses built-in defaults.

The desktop's `PATH` may differ from your terminal's. If `seekey` is not on it, use the binary's absolute path in the entry below; do not rely on `~` or shell startup files in a desktop entry.

## Desktops supporting XDG autostart (e.g. GNOME and KDE Plasma)

Create `$XDG_CONFIG_HOME/autostart/seekey.desktop` (normally `~/.config/autostart/seekey.desktop`):

```ini
[Desktop Entry]
Type=Application
Name=Seekey
Comment=Keyboard visualizer overlay for Wayland
Exec=seekey --xdg
Terminal=false
Categories=Utility;
X-GNOME-Autostart-enabled=true
```

## Hyprland

For a Lua configuration, use the [`hyprland.start` event](https://wiki.hypr.land/configuring/core/autostart/) in `~/.config/hypr/hyprland.lua`:

```lua
hl.on("hyprland.start", function()
    hl.exec_cmd("seekey --xdg")
end)
```

If your setup still uses **hyprlang** (`~/.config/hypr/hyprland.conf`), use its syntax instead:

```ini
exec-once = seekey --xdg
```

## Sway

Add to `~/.config/sway/config`:

```
exec seekey --xdg
```

## niri

Add to `~/.config/niri/config.kdl`:

```kdl
spawn-at-startup "seekey" "--xdg"
```

## river-classic (`riverctl`)

Add to `~/.config/river/init`:

```sh
riverctl spawn 'seekey --xdg'
```

## Wayfire

Add to `~/.config/wayfire.ini`:

```ini
[autostart]
seekey = seekey --xdg
```

## labwc

Add to `~/.config/labwc/autostart` (make it executable):

```sh
#!/bin/sh
seekey --xdg &
```

## What about a systemd user service?

Use one only if your desktop integrates the user manager with its graphical session: it must start the service after the display and session bus are available, pass the correct Wayland/session environment and stop it with that session. `default.target` can start before login or persist after logout; `After=graphical-session.target` alone does not supply the environment or identify a usable seat. If you cannot rely on that integration, use the session's own startup entry above.

## Passing config / flags at startup

Add supported command-line flags to the same launch command (see [[Configuration]]). For example, in an XDG autostart entry:

```ini
Exec=seekey --xdg --typing-display off
```

`off` hides ordinary typing, not all shortcuts or non-text activity. If no activity may be shown, do not autostart the overlay.
