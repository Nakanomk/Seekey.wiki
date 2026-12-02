# Seekey Wiki

**Language:** **English** · [简体中文](Home.zh-CN)

Welcome! Seekey is a tiny Wayland input visualizer. Show recent keys, mouse clicks and touchpad actions in floating **bubbles**, or let **Bongo Cat** play along on a little keyboard.

```
[ Ctrl + F2 ]  [ Ctrl + F2 x3 ]  [ hello world ]
```

New here? Start with [[Installation]], or [[Build from Source]] to try it without installing. This Wiki covers the [v0.3.3 GitHub release](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.3), which is not published to the AUR.

After a default user install, open settings from your Wayland session:

```sh
"$HOME/.local/bin/seekey" --xdg --config-gui
```

Try the sample first: it uses synthetic input, so there are no real keys on screen and no input-device permissions to set up. Prefer a terminal? Use `--config-tui` instead. Both this command and the desktop entry use `--xdg` to share settings.

Ready to go live? Check [[Configuration]] for what viewers can see, then choose **Start key overlay** in settings. If the preview works but live input doesn't, start with [[Troubleshooting]]: installing Seekey does not grant input access. Stop the overlay before entering anything sensitive if you cannot show even shortcuts or other activity.

---

## Pages

**Getting started**
- [[Installation]] — install Seekey, try the preview or clean up an older install
- [[Build from Source]] — get the build dependencies and try Seekey without installing
- [[Configuration]] — find your settings, switch to Bongo Cat or hide typed keys
- [[Configuration Reference]] — look up a key, its range or its default
- [[GUI Editor]] — preview, save and start or stop the overlay
- [[TUI Editor]] — change settings and look up terminal shortcuts

**Behaviour & compatibility**
- [[Compositor Compatibility]] — layer-shell vs fallback per desktop
- [[Window Position]] — layer-shell anchoring, output selection and ordinary-window limits
- [[Autostart]] — choose how to launch Seekey at graphical login

**Looks**
- [[Themes and Icons]] — built-in presets, custom colors, custom key glyphs
- [[Matugen Integration]] — wallpaper-driven colors via `@matugen:<role>`
- [[StackLife on niri]] — optional compositor-rendered optics for bubbles; stock niri renders them flat

**For contributors**
- [[Architecture]] — how the source is laid out (read this if the code confuses you)
- [[Testing]] — running and understanding the unit tests
- [[Translations]] — adding a new language

**Reference**
- [[Troubleshooting]] — diagnose missing input, the wrong monitor or a theme that won't update
