# GUI Editor

**Language:** **English** · [简体中文](GUI-Editor.zh-CN)

`seekey --config-gui` opens settings. When available, a **real [fuzzel](https://codeberg.org/dnkl/fuzzel) ≥ 1.11** runs the native menu using its own configuration. Fuzzel is optional: a missing, incompatible or misconfigured executable selects the built-in GTK backend instead.

## Requirements

- **fuzzel ≥ 1.11** for the native menu. Seekey uses `fuzzel --dmenu` for
  every list page and `--search` / `--prompt-only` for value input pages;
  both input flags arrived in fuzzel 1.11.
- Before the first page opens, Seekey probes `fuzzel --check-config` with
  those baseline flags. The probe validates the flags *and* your
  `fuzzel.ini`; if it fails, the built-in menu is used instead and a note is
  printed.
- On fuzzel 1.14 and newer, a second capability probe enables
  `--only-match` on list pages. Free-typed text then filters the current page
  but cannot be mistaken for an action. Older supported versions retain the
  previous re-prompt behavior.
- Fuzzel 1.15's upstream IME support applies automatically to value input
  pages. Seekey's interaction flags do not override theming, fonts, anchor,
  or padding, so those still come from your `fuzzel.ini` — including colors
  written there by Matugen.

## Live overlay preview

When the real input overlay is not running, opening the GUI starts a sample
overlay that renders representative shortcut, typing, and arrow bubbles with
the current in-memory settings. It restarts when an unsaved setting changes.
If the real overlay is already running, it remains visible and the sample is
suppressed, so the menu never creates a second key-rendering frame. Stopping
the real overlay from the menu starts the sample; starting the real overlay
removes the sample first.

The sample reads a private temporary ini file, does not open evdev, does not
save edits, and does not alter the remembered monitor. Closing the menu stops
it and removes the temporary file. Only one editor preview can exist per user.

This is a synthetic child, not a live editor for an existing input overlay. General appearance edits require saving and restarting the real overlay. Changes to an already-watched Matugen palette and editor requests for stricter privacy are separate live operations.

## Pages

The menu is a tree of short-lived fuzzel pages. Each list page shows the
current values; type to filter and press `Enter` to open or apply, `Esc` to
go back. Input pages are a bare fuzzel input box pre-filled with the current
value: `Enter` applies, an empty input keeps the current value, and an
invalid value (out-of-range number, unparsable color) is re-asked with the
rejected text still in the box.

- **Root** — start/stop the key overlay, use the Matugen palette, the four
  settings groups (General, Layout, Appearance, Placeholder), the desktop
  launcher preference, save/reload, and quit. The prompt shows `*` while
  there are unsaved changes.
- **Groups** — one row per setting in `name          value` form.
- **Bools / choices** — pick one value; the current one is marked `*`.
  Choosing a theme also applies its color preset immediately.
- **Numbers, text, colors** — input pages as described above. The valid
  range is shown in the prompt for numeric settings.

## Controls

- `Enter` opens or applies the selected item; `Esc` goes back, and at the
  root it asks to quit.
- **Start key overlay** saves any pending edits first, closes the sample and waits for the real overlay to acknowledge its effective privacy. A process launch alone is not confirmation. A menu launch uses the stricter of its privacy mode and the saved file. **Stop key overlay** asks the running overlay to exit; the menu can then show the synthetic sample again.
- **Use Matugen colors** requires a usable palette: the native fuzzel root hides the item when unavailable; the GTK backend disables it.
- **Save configuration** reports persistence and live privacy separately. Tightening can succeed even if writing fails; `Saved` alone does not establish live protection. If privacy is unconfirmed, stop the overlay and restart with the intended configuration before relying on it. Relaxing privacy always requires a restart.
- Quitting with unsaved changes asks whether to save or discard them.

When no config file was selected, **Save configuration** writes
`<cwd>/seekey.ini`, matching plain Seekey and the TUI. Desktop launches pass
`--xdg`, so their menu continues to save `$XDG_CONFIG_HOME/seekey/config.ini`.

When the editor was opened with `--matugen <path>`, the same path is used by
the live preview and by **Start key overlay**.

The `font-family` setting is a plain input page in the fuzzel menu
(`inherit` keeps the desktop default). The built-in GTK fallback offers the
same field plus a searchable list of installed Pango font families.

## Built-in fallback menu

Without a usable fuzzel, `seekey --config-gui` opens a compact GTK menu
with the same pages, search-as-you-type, live preview, and start/stop
actions. It always uses Seekey's built-in theme; it does not read
`fuzzel.ini`. Where the Wayland compositor and library support layer-shell (including capable KWin setups), the GTK menu can use it and request keyboard input while open. Otherwise it uses an undecorated regular GTK window; placement is up to the desktop.

## Desktop entry

Installation adds `dev.seekey.desktop`. Its main action runs:

```sh
seekey --xdg --desktop-launch
```

On the first desktop launch, Seekey asks whether later desktop launches should
open this menu or start the overlay directly. The choice is stored in
`$XDG_STATE_HOME/seekey/window.ini`. It can be changed under **Desktop
launcher** in the GUI. `seekey --config-gui` always opens the menu regardless
of that preference.

The desktop entry also exposes explicit **Open settings** and **Start key
overlay** actions.
