# Architecture

**Language:** **English** · [简体中文](Architecture.zh-CN)

## From a device to the display

The overlay can exist without permission to read a single key. On current `main`, the real input path is:

```text
login1 verifies local session and seat
  → read permission + udev seat check on the opened device
  → libevdev (keyboard, hotkeys, mouse) / libinput (touchpad)
  → poll worker: track physical state, apply typing privacy
  → FIFO of permitted display events and key-state changes
  → GTK main-context idle source → bubbles or Bongo Cat
```

**Who may capture?** [`session_guard.c`](https://github.com/Nakanomk/Seekey/blob/main/src/session_guard.c) asks login1 on the system bus about the process's session. It admits only an active, unlocked, local session belonging to the same user, with a verified seat. It does not substitute whichever session happens to be active. [`input_seat.c`](https://github.com/Nakanomk/Seekey/blob/main/src/input_seat.c) checks the opened character device's identity against initialized udev input metadata; missing `ID_SEAT` on such a device means `seat0`, but a missing udev record is not authorization. libinput's actual touchpad fd is checked too. A readable node or `input` group membership alone is insufficient.

**What reaches GTK?** [`input.c`](https://github.com/Nakanomk/Seekey/blob/main/src/input.c) polls the readers, stop fd, udev monitor and `/dev/input` directory watch. Device changes trigger rescans; a healthy inotify watch has no periodic scan. An unavailable or invalid directory watch is retried; loss of the **seat monitor** instead disables input. The worker resynchronizes dropped evdev events and tracks held keys per device. Kernel autorepeat is not a new physical press. Optional pointer events describe buttons and scroll actions, not pointer motion or raw finger contacts.

The worker applies `typing-display` **before** queuing display data: `full` is the default; `masked` sends a typing indication without the character, key identity or length in the label; `off` suppresses character-capable keys. Modifier state never declassifies such a key, so both private modes protect the `A` in `Ctrl+A`, along with non-US and keypad text, including in debug output and Bongo key states. Non-text shortcuts such as `Ctrl+F2` can remain visible. A GTK idle source drains queued records in bounded batches; the worker never draws widgets.

**What happens on revocation?** [`main.c`](https://github.com/Nakanomk/Seekey/blob/main/src/main.c) stops and joins the worker, closes the readers and discards pending deliveries, typing buffers, displayed bubbles and held cat keys. Capture resumes only after authorization. Tightening privacy also clears old-policy data before fresh readers can publish. The guard relies on the desktop reporting locks to login1; it cannot detect password fields or unreported locks. Stop the overlay when activity itself must stay private.

## Rendering and placement

- **Bubbles:** `main.c` groups typing and repeated actions, limits visible items and schedules expiry or fade. [`keynames.c`](https://github.com/Nakanomk/Seekey/blob/main/src/keynames.c) maps reported evdev codes to labels and icons; [`style.c`](https://github.com/Nakanomk/Seekey/blob/main/src/style.c) builds the GTK styles. It does not receive text committed by an input method.
- **Bongo Cat:** [`bongo.c`](https://github.com/Nakanomk/Seekey/blob/main/src/bongo.c) draws embedded artwork and [`bongo_layout.c`](https://github.com/Nakanomk/Seekey/blob/main/src/bongo_layout.c) maps permitted key states onto a fixed US-labelled 105-key drawing. The [GResource manifest](https://github.com/Nakanomk/Seekey/blob/main/data/seekey.gresource.xml) packages the art with the binary. The cat is not a second input reader.
- **Position:** [`layer_shell.c`](https://github.com/Nakanomk/Seekey/blob/main/src/layer_shell.c) requests the `OVERLAY` layer, bottom anchoring and keyboard mode `NONE`; an empty surface input region lets pointer events pass through. Without layer-shell, `auto` uses a normal transparent window positioned by the compositor; `required` fails for the real overlay. `window_state.c` remembers the output connector on a best-effort basis.
- **Optional optics:** [`glass.c`](https://github.com/Nakanomk/Seekey/blob/main/src/glass.c) sends geometry, palette and opacity over the [StackLife protocol](https://github.com/Nakanomk/Seekey/blob/main/protocols/seekey-stacklife-v1.xml). It sends no key labels and receives no pixels. Only the patched niri compositor samples the composed scene below the bubble layer. Stock niri can anchor the same flat GTK bubbles without providing this material. See [StackLife on niri](StackLife-on-niri).

## Configuration and process boundaries

[`config.c`](https://github.com/Nakanomk/Seekey/blob/main/src/config.c) resolves the selected INI, applies themes and overrides, and resolves Matugen roles. Most settings are startup settings. A bubble overlay using a dynamic palette watches the selected JSON, not the desktop. A valid update refreshes the existing surface; a failed refresh keeps the last valid colors.

The GUI (`fuzzel_menu.c` or the built-in GTK backend in `gui.c`) and ncurses TUI (`tui.c`) use [`preview_session.c`](https://github.com/Nakanomk/Seekey/blob/main/src/preview_session.c) to preview unsaved appearance. Its child receives a private configuration and generates synthetic events; it never opens real input devices. Overlay, preview and input locks serve separate purposes: a normal overlay and an editor preview do not compete for the screen, and two readers cannot capture simultaneously.

[`privacy_settings.c`](https://github.com/Nakanomk/Seekey/blob/main/src/privacy_settings.c) distinguishes writing settings from confirming the running overlay's privacy state. An editor can request stricter typing privacy through a session-bus action; the real overlay also watches the selected INI for tightening. Neither path live-applies arbitrary appearance changes or relaxes privacy. See [Configuration](Configuration) for user-visible behavior and [Testing](Testing) for the isolated tests of these boundaries.
