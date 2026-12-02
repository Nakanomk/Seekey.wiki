# Troubleshooting

**Language:** **English** · [简体中文](Troubleshooting.zh-CN)

Preview works but the live overlay doesn't? Wrong screen or wrong colors? Start with the checks below for [v0.3.3](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.3). You don't need to record real keys to diagnose these problems.

## No bubbles appear on first run

1. **Try the sample.** Open `seekey --xdg --config-gui` from your desktop session. If no live overlay is open, the editor can show sample events without reading any devices. If those render but nothing shows when you go live, check the two input requirements below.
2. **Check where Seekey starts.** Run it as yourself from your graphical login, not via `sudo`, SSH or a boot job. In that login, check session metadata without recording input:

   ```sh
   id -u
   loginctl show-session self -p User -p Seat -p Active -p Remote -p LockedHint
   ```

   `User` should match your UID. Look for a seat, `Active=yes`, `Remote=no` and `LockedHint=no`. If `self` doesn't resolve, use `loginctl list-sessions` to find your graphical session and check its ID. This checks the terminal's session, not the session of an overlay launched elsewhere. The **capture process itself** must belong to the verified session; setting `XDG_SESSION_ID` won't fix a sessionless launch. See [[Autostart]] if it works from a terminal but not on login.
3. **Check the keyboard's access and seat.** Replace `eventN` with the keyboard's node and inspect its ACL and device properties:

   ```sh
   getfacl /dev/input/eventN
   udevadm info --query=property --name=/dev/input/eventN
   ```

   The node must be readable by your user, initialized by udev as an input device and assigned to that session's seat. An initialized input device with no `ID_SEAT` belongs to `seat0`. Seekey v0.3.3 does not grant device access. If the OS hasn't authorized access, use the preview or check local policy with your administrator; don't broaden permissions to make the overlay work. See [[Installation]] for cleanup of older rules.
4. **Check what your settings show.** Bongo Cat replaces the bubbles, and mouse display is off by default. `typing-display=off` hides character-capable keys, including the `A` in `Ctrl+A`; `masked` shows a fixed label instead. A non-text shortcut such as `Ctrl+F2` can still appear in bubble mode. Stop the overlay if even that activity is sensitive.

## Input stops after reconnecting a keyboard or dock

Check the **new** device node's ACL and seat using the commands above. Seekey normally notices device and permission changes on its own; it retries roughly every five seconds only when the `/dev/input` watch is unavailable.

If udev's seat monitor fails, Seekey pauses capture rather than reading from an unverified device. Once udev is working again, reactivate the session or restart the overlay with the same settings. A lock reported to login1 also clears queued input, visible bubbles and held cat keys; this is expected.

## Config changes aren't applied

Use the **same selector** as your launcher. To inspect the desktop entry's XDG selection, or check a known file from a source checkout, respectively:

```sh
seekey --xdg --print-config
./seekey --config seekey.ini.example --validate-config
```

Neither command starts capture. If the printed path isn't the one you edited, use the [configuration lookup rules](Configuration#where-the-config-comes-from) to check the launcher. If Seekey rejects a linked config, select a regular file with no other hard links.

If the path is right, **save, stop and start the overlay** with the same settings. Use the GUI's Stop and Start actions or your original launcher. Dynamic palette updates and stricter typing privacy are exceptions that can apply live. **Saved** means the file was written, not that the running overlay confirmed the new privacy setting. If that confirmation is missing, stop before sensitive input and restart with the intended settings. See [[Configuration]] and [[GUI Editor]].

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

If Seekey reports that `XDG_RUNTIME_DIR` is missing or unsafe, use your own graphical login and its private, user-owned runtime directory. Don't point the overlay or editor at `/tmp` or a shared directory.

## Still stuck

In an [issue](https://github.com/Nakanomk/Seekey/issues), include the install source or commit, compositor/backend, config selector and the expected versus actual behavior. Share the relevant redacted error or settings only. Do not attach real keystrokes, `--debug-input` logs, personal paths or desktop captures; the [test fixtures](Testing) can reproduce input and rendering with synthetic events.
