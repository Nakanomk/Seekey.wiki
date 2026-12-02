# Build from Source

**Language:** **English** · [简体中文](Build-from-Source.zh-CN)

These steps build Seekey from the current `main` checkout. For the installer, including input-device setup, see [[Installation]].

## 1. Install dependencies

You need a C toolchain, make, pkg-config, gettext, `glib-compile-resources` and `wayland-scanner`. The [Makefile](https://github.com/Nakanomk/Seekey/blob/main/Makefile) uses GTK 4, Wayland client, GLib/GIO Unix, libevdev, **libinput ≥ 1.19**, libudev, ncursesw and JSON-GLib development files.

| Distro | Command |
|---|---|
| Arch | `sudo pacman -S gtk4 glib2 wayland libevdev libinput systemd-libs json-glib ncurses gettext pkgconf gcc make` |
| Fedora | `sudo dnf install gtk4-devel glib2-devel wayland-devel libevdev-devel libinput-devel systemd-devel json-glib-devel ncurses-devel gettext pkgconf-pkg-config gcc make` |
| Debian / Ubuntu | `sudo apt install libgtk-4-dev libglib2.0-dev-bin libwayland-dev libevdev-dev libinput-dev libudev-dev libjson-glib-dev libncurses-dev gettext pkg-config build-essential` |
| openSUSE | `sudo zypper install gtk4-devel glib2-devel wayland-devel libevdev-devel libinput-devel libudev-devel ncurses-devel json-glib-devel gettext-tools pkg-config gcc make` |
| Alpine | `sudo apk add gtk4.0-dev glib-dev wayland-dev libevdev-dev libinput-dev eudev-dev ncurses-dev json-glib-dev gettext pkgconf gcc make musl-dev` |
| Void | `sudo xbps-install gtk4-devel glib-devel wayland-devel libevdev-devel libinput-devel libudev-devel ncurses-devel json-glib-devel gettext pkg-config gcc make` |

### Optional: `gtk4-layer-shell`

For anchored overlays, install the library's development package **before building** and use a Wayland compositor that implements layer-shell. Otherwise Seekey can use an ordinary transparent window, whose placement the desktop controls. Layer-shell alone does not enable optical bubbles; see [[Compositor Compatibility]] and [[StackLife on niri]].

```sh
# Arch
sudo pacman -S gtk4-layer-shell
# Fedora
sudo dnf install gtk4-layer-shell-devel
```

Package availability varies by release. If your distribution lacks the development package, consult the [upstream build instructions](https://github.com/wmww/gtk4-layer-shell).

## 2. Build

```sh
make                # build seekey
```

`wayland-scanner` generates the client header and protocol code from [the StackLife protocol XML](https://github.com/Nakanomk/Seekey/blob/main/protocols/seekey-stacklife-v1.xml); `glib-compile-resources` embeds the Bongo Cat assets from [the resource manifest](https://github.com/Nakanomk/Seekey/blob/main/data/seekey.gresource.xml). Both are normal build steps, including for flat rendering.

The Makefile auto-detects `gtk4-layer-shell` via pkg-config (probing both
`gtk4-layer-shell` and `gtk4-layer-shell-0` pc-file names) and links it
**before** GTK4. That ordering is required: gtk4-layer-shell registers a
static constructor that must run before libwayland-client is initialized,
otherwise `gtk_layer_init_for_window()` fails.

## 3. Validate and configure

```sh
./seekey --config seekey.ini.example --validate-config
./seekey --xdg --config-gui
```

Validation does not start the overlay or read input devices. When ready, start `./seekey --xdg` from your own active, unlocked graphical session. Both device read permission and login1 session/seat checks must pass. See [[Installation]] and [[Configuration]].

## 4. (Optional) Install manually

`PREFIX` is the final runtime location (default `/usr/local`); the locale path is compiled into the binary. When changing prefix after building, force the rebuild and use the same prefix at install and uninstall:

```sh
make -B PREFIX="$HOME/.local"
make install PREFIX="$HOME/.local"
# To remove later: make uninstall PREFIX="$HOME/.local"
```

For a package, stage the same layout without changing the runtime prefix:

```sh
make -B PREFIX=/usr
make install PREFIX=/usr DESTDIR="$PWD/pkg"
```

Under the prefix, `make install` writes `bin/seekey`, `share/seekey/seekey.ini.example`, the desktop entry, translations and the Bongo Cat artwork license. It does **not** install the udev rule, grant device access or install a patched compositor.

## Makefile targets

| Target | What it does |
|---|---|
| `make` / `make all` | Build `seekey` + compile translations (`.mo`) |
| `make check` | Build and run the core, privacy and overlay tests |
| `make install` | Install binary, config sample, desktop entry, translations and artwork license |
| `make uninstall` | Remove installed files |
| `make pot` | Regenerate `po/seekey.pot` from source (needs `xgettext`) |
| `make mo` | Compile `.po` → `.mo` under `locale/` |
| `make format` | Run `clang-format` on `src/` and `tests/` (if installed) |
| `make clean` | Remove build artifacts + `locale/` |

See [[Testing]] for the test setup and [[Translations]] for the i18n workflow.
