# TUI Editor

**Language:** **English** · [简体中文](TUI-Editor.zh-CN)

`./seekey --config-tui` edits settings on four pages: **General, Layout, Appearance, Placeholder**. Edit `[icons]` directly in the INI file.

If the real input overlay is not running, a sample overlay opens alongside the
TUI and renders representative key bubbles while previewing in-memory changes.
If the real overlay is already running, it stays visible and the sample is
suppressed, preventing two key-rendering frames. The sample does not capture
physical input, and its process and temporary ini are removed when the TUI
exits.

The real overlay does not adopt unsaved appearance changes. Save and restart it for general settings; a watched palette can refresh live, and editor Save can tighten running privacy.

The **top bar** shows the path to the active config file and an `[Unsaved]`
indicator when there are uncommitted changes.

## Keybindings

| Key | Action |
|---|---|
| `Up` / `Down` or `k` / `j` | Select field |
| `Left` / `Right` or `h` / `l` | Adjust numeric / choice / color / bool |
| `Tab` / `Shift-Tab` | Next / previous page |
| `g` / `G` | First / last page, selecting its first field |
| `Enter` | Edit (numbers / strings / colors) or open picker (choice / theme / color) |
| `s` | Save to current path |
| `S` | Save as a new path |
| `r` | Reset the current field to its default |
| `R` | Reset **all** fields to defaults (confirms first) |
| `L` | Reload from disk (discards pending changes, confirms first) |
| `W` | Reset window state (forget the saved monitor) |
| `?` | Show full help |
| `q` / `Esc` | Quit (asks to save if there are unsaved changes) |

## Field types

- **`TUI_CHOICE`** fields (`align`, `disappear`, `layer-shell`, `theme`) —
  `Enter` opens a list picker, so you never type option names from memory.
- **Color fields** — `Enter` opens a 24-color palette; press `c` to type a
  custom GTK CSS value such as `#rrggbb`, `rgba(...)`, `alpha(...)`, a named
  color, or `@matugen:<role>`. Invalid values are rejected with an error.
- **Radius** — enter `auto` for the capsule or 0–80 for a fixed flat radius (`0` is square); this does not reshape the optical lens.
- **Numbers, strings and booleans** — `Enter` edits a value or toggles a boolean; arrow keys adjust supported fields.

`s` and `S` report **disk save** and **live typing privacy** separately. Tightening can reach the running overlay even when the file cannot be written; saving successfully does not guarantee live acknowledgement. If unconfirmed, stop the overlay before sensitive input. Restart it with the intended saved config to relax privacy.

## Window state reset (`W`)

`W` forgets the saved monitor in `$XDG_STATE_HOME/seekey/window.ini`. Without that target the next layer-shell placement is up to the compositor; this does not guarantee the currently focused output. See [Window Position](Window-Position).
