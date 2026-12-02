# Seekey Wiki

**Language:** **English** · [简体中文](Home.zh-CN)

Seekey shows keyboard, mouse and touchpad actions as **bubbles**, or animates a **Bongo Cat** at a keyboard. This Wiki describes `main`; the [v0.3.1 release](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.1) and stable packages do not necessarily include everything here.

```
[ Ctrl + C ]  [ Ctrl + C x3 ]  [ hello world ]
```

Start with [[Installation]] (or [[Build from Source]] for a manual build). After a default user install, open settings from your Wayland session:

```sh
"$HOME/.local/bin/seekey" --xdg --config-gui
```

In settings you can preview synthetic input before starting the live overlay. The desktop entry also uses `--xdg`. For a terminal editor use `--xdg --config-tui`.

Live input needs **both** read access to the event devices **and** an active, unlocked local login1 session belonging to you, with devices on its seat. If no events appear, check [[Troubleshooting]] before changing permissions. Seekey does not detect password fields: review [[Configuration]] before sharing your screen, or stop the overlay if no activity may be visible.

---

## Pages

**Getting started**
- [[Installation]] — `install.sh` options, distro dependencies, input permissions
- [[Build from Source]] — manual build, dependencies per distro, Makefile targets
- [[Configuration]] — the config file, lookup order, common settings
- [[Configuration Reference]] — every key, its type, range, and default
- [[GUI Editor]] — searchable graphical editor and desktop-entry behavior
- [[TUI Editor]] — keybindings for `--config-tui`

**Behaviour & compatibility**
- [[Compositor Compatibility]] — layer-shell vs fallback per desktop
- [[Window Position]] — layer-shell anchoring, output selection and ordinary-window limits
- [[Autostart]] — start seekey with your compositor / desktop

**Looks**
- [[Themes and Icons]] — built-in presets, custom colors, custom key glyphs
- [[Matugen Integration]] — wallpaper-driven colors via `@matugen:<role>`
- [[StackLife on niri]] — optional compositor-rendered optics for bubbles; stock niri renders them flat

**For contributors**
- [[Architecture]] — how the source is laid out (read this if the code confuses you)
- [[Testing]] — running and understanding the unit tests
- [[Translations]] — adding a new language

**Reference**
- [[Troubleshooting]] — input permissions, fallback mode, no bubbles, etc.
