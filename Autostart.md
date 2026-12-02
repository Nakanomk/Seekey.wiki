# Autostart

**Language:** **English** · [简体中文](Autostart.zh-CN)

Want the overlay ready when you log in? Pick **one** of the examples below for your Wayland desktop, after trying the live overlay there by hand. The installer doesn't enable autostart or grant device access. Seekey must be able to read the device, and login1 must verify the capture process's **own** active, unlocked, local session on the device's seat. A boot job or SSH login isn't a substitute.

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

Prefer the desktop or compositor startup entry above. A user service can have the right display environment and still run **outside** your login session. `After=graphical-session.target` or setting `XDG_SESSION_ID` won't make login1 associate it with that session. Use a service only if your desktop actually launches the process in the verified session, supplies its display and private runtime directory, and stops it at logout. Don't attach a long-running overlay to `default.target`.

## Passing config / flags at startup

Add supported command-line flags to the same launch command (see [[Configuration]]). For example, in an XDG autostart entry:

```ini
Exec=seekey --xdg --typing-display off
```

`off` hides character-capable keys, including the `A` in `Ctrl+A`. Non-text shortcuts such as `Ctrl+F2` and other actions can still be visible. If no activity may be shown, don't autostart the overlay.
