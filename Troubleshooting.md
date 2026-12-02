# Troubleshooting

**Language:** **English** · [简体中文](Troubleshooting.zh-CN)

These diagnostics apply to current `main`. The latest stable release, [v0.3.1](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.1), need not include the behavior described here. Start with status and configuration, **not** a recording of real input.

## No bubbles appear on first run

1. **Check the session, not just device permissions.** Start Seekey as your desktop user from the actual graphical login, not via sudo or SSH. From a terminal in that login, inspect metadata without capturing input:

   ```sh
   id -u
   loginctl show-session self -p User -p Seat -p Active -p Remote -p LockedHint
   ```

   Compare `User` to your UID; expect a seat, `Active=yes`, `Remote=no` and `LockedHint=no`. If `self` does not resolve, use `loginctl list-sessions` to identify your graphical login and inspect that ID. This describes the shell's session, not proof that a separately launched overlay belongs to it. If login1 cannot verify the overlay's local session, input stays closed. Locks must be reported by the desktop; password fields and unreported locks are not detected.
2. **Check the device on that seat.** For the particular keyboard event node, inspect its ACL with `getfacl /dev/input/eventN` and its metadata with `udevadm info --query=property --name=/dev/input/eventN` (replace `eventN`). The node must be readable by your user, initialized by udev as an input device, and assigned to the verified seat. Missing `ID_SEAT` on an initialized input device means `seat0`. Prefer the `uaccess` rule in [Installation](Installation). The `--input-group` fallback grants broad, persistent device access to other processes run by group members too; it does not bypass Seekey's session or seat checks.
3. **Check what is supposed to appear.** `visual-mode=bongocat` displays a cat rather than a bubble row, `show-mouse` is off by default, and `typing-display=off` hides ordinary typing. `masked` shows a fixed label, not a count. Explicit shortcuts and non-text actions can still show in either private mode. Stop the overlay if no activity may be disclosed.

## Input stops after reconnecting a keyboard or dock

A healthy `/dev/input` watch triggers a rescan on node or permission changes; there is **no periodic five-second scan** while it is working. An unavailable or invalid directory watch is retried at roughly five-second intervals. On hotplug, recheck the **new** node's ACL and seat. The worker can discover eligible devices even when no keyboard was initially readable.

Do not confuse a lost directory watch with a lost **udev seat monitor**. If the latter fails, the worker disables input and drops its backlog rather than reading without seat verification. Restore udev, then reactivate the session or restart the overlay with the same configuration. When login1 revokes the session (for example on a reported lock), clearing pending input, displayed bubbles and held cat keys is intentional.

## Config changes aren't applied

Use the **same selector** as your launcher. To inspect the desktop entry's XDG selection, or check a known file from a source checkout, respectively:

```sh
seekey --xdg --print-config
./seekey --config seekey.ini.example --validate-config
```

These commands exit without starting the input reader. `--config PATH` wins; otherwise `--xdg` explicitly selects the XDG file. Without either option, only an existing `seekey.ini` in the working directory is considered before built-in defaults. A missing XDG file gives defaults on launch, not the working-directory file; validation needs an existing file. A missing explicit `--config` file is an error for launch/print/validate, but can be an editor or initialization target.

Unsaved appearance is previewed by a synthetic child **only when there is no real overlay**. To apply most saved settings, use the editor's Stop and Start actions with the same file, or stop and relaunch via your original launcher. Do not kill all Seekey processes or switch selectors. Dynamic palette colors and *stricter* typing privacy can change live. Read both parts of the privacy notice: saving does not prove that tightening was confirmed, and a failed save does not undo a live tightening. If unconfirmed, stop the overlay until you can restart with the intended saved policy; relaxing privacy always needs a restart. See [Configuration](Configuration) and [GUI Editor](GUI-Editor).

## Grouped text does not match my keyboard layout

Seekey reads evdev codes, not committed XKB/IME text. The built-in US mapping can differ from what your application receives; Bongo's 105-key drawing also has fixed US legends. For an unexpected Fn icon, distinguish a reported action code from a plain F1–F24 key: Seekey does not guess vendor mappings and cannot show an action the firmware never reports. See [Themes and Icons](Themes-and-Icons).

## Matugen colors not applied

Check the selected path **in the launcher's environment**: `--matugen PATH`, otherwise nonempty `MATUGEN_COLORS`, otherwise `${XDG_CACHE_HOME:-$HOME/.cache}/matugen/colors.json`. This chooses one cache base, not a search through both. An unusable `--matugen` path fails startup; a missing implicitly selected palette is silent, while a malformed one warns.

Use `theme=matugen` or an `@matugen:` color reference. A literal color override stays fixed. The bubble renderer watches the selected file and keeps the last valid palette on a failed update; it does not need a restart per wallpaper change. Write complete native JSON (including v4) or a supported flat export, preferably via a temporary file in the same directory followed by rename. If colors still look static, check for a complete `primary_container`/`on_primary_container` pair, or `surface`/`on_surface`. See [Matugen Integration](Matugen-Integration).

## Fallback window, wrong output or flat bubbles

- **Placement:** read the startup notice for the backend and layer-shell failure reason. Stock GNOME lacks layer-shell; KWin on Wayland can support it. Check the GTK Wayland backend, `gtk4-layer-shell` and the `layer-shell` setting. `auto` can fall back to a normal transparent window; `off` selects it deliberately. `required` makes a real overlay fail rather than silently use a normal window. A custom build may need to link `gtk4-layer-shell` before GTK4. See [Compositor Compatibility](Compositor-Compatibility).
- **Output:** a fallback window's content can be aligned inside it, but the compositor controls the window position. On layer-shell check margins, alignment and whether the saved output still exists. `W` in the TUI forgets only the remembered monitor; it does not pin to the currently focused output. Do not remove the whole state file. See [Window Position](Window-Position).
- **Material:** layer-shell anchoring is not optical support. Stock niri, ordinary windows and Bongo mode do not provide StackLife bubbles. Even with patched niri, disabled optics, high contrast or power saver keep the flat material. `key-radius=auto` makes a capsule; an explicit `0..80` is for the flat renderer only. See [StackLife on niri](StackLife-on-niri).
- **Opaque background or blocked clicks:** current Seekey removes GTK's generic `background` class and gives its mapped surface an empty input region. Check for custom CSS targeting the overlay or another overlapping window. See the original [GTK theme report](https://github.com/Nakanomk/Seekey/discussions/2).

## Editor or build problems

`--config-gui` prefers real fuzzel (1.11 or newer); if unavailable or unusable it uses the built-in GTK menu. A GTK menu that does not match your fuzzel theme is expected. Unavailable Matugen choices are hidden by the fuzzel backend and disabled in GTK. If the ncurses editor looks garbled, check that the terminal's `$TERM` and terminfo match the actual terminal. For missing development packages or build tools, use [Build from Source](Build-from-Source).

## Still stuck

In an [issue](https://github.com/Nakanomk/Seekey/issues), include the install source or commit, compositor/backend, config selector and the expected versus actual behavior. Share the relevant redacted error or settings only. Do not attach real keystrokes, `--debug-input` logs, personal paths or desktop captures; the [test fixtures](Testing) can reproduce input and rendering with synthetic events.
