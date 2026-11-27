# Troubleshooting

**Language:** **English** · [简体中文](Troubleshooting.zh-CN)

Common problems and fixes.

## No bubbles appear on first run

**Cause:** seekey cannot read `/dev/input/event*`; those nodes are normally
unavailable to unprivileged processes.

**Fix (recommended):** run the installer. Its udev rule grants the active
local login session an ACL, without persistent group membership:

```sh
./install.sh
```

The ACL normally takes effect immediately. If the installer reports that
`uaccess` is unavailable, use the broader compatibility fallback and then log
out and back in:

```sh
./install.sh --input-group
```

**Fix (manual):** install the repository rule and reload input devices:

```sh
sudo install -Dm644 data/70-seekey-input.rules \
  /etc/udev/rules.d/70-seekey-input.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=input
```

The rule includes group `input` and mode `0660` for non-logind systems, but
joining that group should remain an explicit fallback: every member can read
all keyboard and mouse events.

**Quick check** (does seekey see input at all?):

```sh
./seekey --debug-input
```

This prints every raw evdev event to stderr. If you see events but no
bubbles, it's a rendering/compositor issue (keep reading). If you see
nothing, it's a permissions issue (or no keyboard is being detected — check
that the device has keyboard keys).

## Input stops after reconnecting a keyboard or dock

Seekey watches `/dev/input` and automatically drops disconnected devices and
opens replacement event nodes. A five-second fallback scan covers missed
filesystem notifications. Run `./seekey --debug-input` to confirm that the new
device is discovered. If it is repeatedly skipped with `Permission denied`,
reload the udev rule. When using the `--input-group` fallback, also log out and
back in after the membership change.

If no readable keyboard exists at launch, Seekey keeps the placeholder visible
and continues watching and scanning `/dev/input`. Fixing permissions or
connecting a keyboard is enough; the overlay does not need to be restarted.

## "using fallback window" notice on startup

When layer-shell is unsupported, the library is unavailable, or it is disabled:

```
seekey: using fallback window: <reason>
seekey: NOTE: layer-shell is not active; the compositor controls window placement.
seekey:       Edge anchoring (style.align / margin / margin-horizontal) and saved monitor selection are unavailable.
```

This is **expected** on non-layer-shell desktops. The overlay still works;
it's just a floating transparent window instead of an edge-anchored layer.
For available positioning methods and desktop-specific limitations, see [[Window Position#pinning-the-window-on-gnome--kde-fallback-mode]].

Setting `layer-shell=off` deliberately uses fallback even on a supported
compositor. The notice explains the mode; it is not a rendering failure.

## Bubbles appear but in the wrong place / wrong monitor

- On layer-shell compositors, position is set by `style.align`,
  `general.margin`, `general.margin-horizontal`. See [[Window Position]].
- On multi-monitor setups, seekey remembers the last monitor in
  `~/.local/state/seekey/window.ini`. To forget it:

  ```sh
  rm ~/.local/state/seekey/window.ini
  ```

  …or press `W` in `--config-tui`.

## `gtk_layer_init_for_window()` fails / layer-shell not working

This usually means gtk4-layer-shell's static constructor ran too late. The
Makefile links `gtk4-layer-shell` **before** GTK4 to avoid this. If you
built manually with a custom link line, make sure gtk4-layer-shell comes
before gtk4. On distros where the pc file is `gtk4-layer-shell-0.pc`, the
Makefile probes both names automatically.

Stock GNOME does not support layer-shell. KDE Plasma on Wayland does support it;
on KDE, check that `gtk4-layer-shell` is installed and `layer-shell` is not `off`.
Use `--layer-shell required` to report an initialization failure instead of
continuing in fallback mode. See [[Compositor Compatibility]].

## Opaque overlay background with GTK themes

Theme or user CSS rules matching `window.background` can paint an opaque
rectangle behind the overlay. Seekey now removes GTK's generic `background`
class from its overlay window while retaining its own transparent styling.
Normal GTK windows keep their theme.

If your installed version predates this fix, rebuild from updated source and
restart Seekey. The report and suggested fix came from
[reivigloss9 in Discussion #2](https://github.com/Nakanomk/Seekey/discussions/2).

## Clicks don't pass through

The overlay sets an empty input region for click-through. If something
underneath isn't receiving clicks:

- Make sure you're not running a second overlay on top.
- On fallback (non-layer-shell) mode, confirm the window is actually
  seekey's and not a different transparent window.

Click-through works the same in both modes by design.

## `--config-tui` looks broken / no colors

The TUI uses ncurses. If it renders without color or garbled, your
`$TERM` may not advertise colors. Try `TERM=xterm-256color ./seekey --config-tui`.

## Config changes aren't applied

- Seekey reads the config **at startup**. Restart it after editing:
  `pkill seekey && ./seekey &`.
- Check which file is actually loaded: `./seekey --print-config` prints the
  source path at the top.
- Remember the lookup order: `--config <path>` → `--xdg` config →
  `<cwd>/seekey.ini` → defaults. There's no implicit `~/.config/` fallback
  unless `--xdg` is used. See [[Configuration]].

## Grouped text does not match my keyboard layout

Seekey receives physical evdev key codes, not text committed by the compositor
or an input method. Its grouped typing uses a built-in US key map. Named keys,
modifiers, and shortcut combinations remain useful on non-US layouts, but
grouped letters and symbols can differ on AZERTY, Dvorak, custom XKB layouts,
or while using an IME. Use `typing-display=masked` or `off` when exact grouped
text is unsuitable.

## Matugen colors not applied

- Seekey doesn't watch the JSON. Re-run `matugen`, then **restart** seekey.
  See [[Matugen Integration]].
- Check the path: `--matugen <path>` > `$MATUGEN_COLORS` >
  `$XDG_CACHE_HOME/matugen/colors.json` > `~/.cache/matugen/colors.json`.
- Unknown roles use the active theme's static fallback. Validate role names in
  `colors.json` if the result looks like the default theme.

## Build fails: package not found

```sh
make
# ... Package gtk4 was not found ...
```

Install the build dependencies for your distro — see
[[Build from Source#1-install-dependencies]]. Or just run `./install.sh`,
which installs deps for you.

## Still stuck

Run with debug to see what's happening:

```sh
./seekey --debug-input        # raw evdev events to stderr
./seekey --print-config       # effective config + source path
./seekey --validate-config    # check the config for problems
```

If you think it's a bug, open an issue at
<https://github.com/Nakanomk/Seekey/issues> with the output of
`./seekey --print-config`, your compositor, and what you expected vs. what
happened.
