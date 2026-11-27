# Installation

**Language:** **English** · [简体中文](Installation.zh-CN)

The repo ships an `install.sh` that does the whole job: detect your distro,
install build dependencies, build seekey, install the binary, and set up
input permissions so seekey can read `/dev/input/event*`.

## Quick install

```sh
./install.sh                # user install (default) -> ~/.local/bin
./install.sh --system       # system install -> /usr/local/bin (uses sudo)
```

The default active-session ACL takes effect immediately. Only the explicit
`--input-group` fallback requires logging out and back in.

## Options

| Option | Effect |
|---|---|
| `--user` | Install to `$HOME/.local` (default) |
| `--system` | Install to `/usr/local` (uses sudo) |
| `--no-input` | Skip input-device access setup |
| `--input-group` | Also grant persistent access through the `input` group |
| `--no-deps` | Don't try to install build dependencies |
| `--force` | Overwrite an existing Seekey udev rule |
| `--dry-run` | Print what would happen, make no changes |
| `--uninstall` | Reverse a previous install |
| `-h`, `--help` | Show help |

## What it does, step by step

1. **Detects your package manager** — pacman / dnf / apt / zypper / apk /
   xbps-install. For an unknown manager it prints the dependency list and
   asks you to install manually.
2. **Installs build deps** — gtk4, libevdev, libinput, ncursesw, json-glib, gettext,
   pkg-config, gcc, make (plus `gtk4-layer-shell` optionally; see
   [[Build from Source]]).
3. **Builds** with `make`.
4. **Installs** the binary, example config, desktop entry, and compiled
   translations under the selected prefix. User builds are compiled with
   `$HOME/.local/share/locale`; system builds use `/usr/local/share/locale`.
5. **Sets up input access** (unless `--no-input`):
   - Installs `/etc/udev/rules.d/70-seekey-input.rules`.
   - Uses the `uaccess` tag so logind grants the active local session an ACL
     for `/dev/input/event*`.
   - Keeps group `input` and mode `0660` in the rule as a compatibility
     fallback, but only adds your user to that persistent group when
     `--input-group` is explicitly requested.
   - Migrates the legacy `99-seekey.rules` and reloads the input-device rules.
6. **Prints compositor hints** — detects your desktop, warns when GNOME / KDE
   requires fallback mode, and reports when a layer-shell compositor was
   detected but this build lacks `gtk4-layer-shell`.

> The installer does **not** add an autostart entry. See [[Autostart]].

The script changes to its own source directory before building, so it can be
invoked by absolute path from another working directory. `--no-deps` disables
automatic package installation but still verifies every required tool and
library.

## Uninstall

```sh
./install.sh --uninstall
```

Removes the binary, data files, and Seekey-marked udev rules. Your config and
any pre-existing `input` group membership are left untouched; group membership
may also be used by other input tools and is therefore never removed
automatically.

## Input permissions

Seekey reads kernel input devices directly, so it needs read access to
`/dev/input/event*`. By default the installer applies a seat-aware
`TAG+="uaccess"` rule. On logind-based desktops this grants access only to the
active local login session and does not require persistent group membership.

If the installer reports that the session ACL is unavailable, use the explicit
compatibility fallback:

```sh
./install.sh --input-group
# Log out and back in only when the installer adds the group membership.
```

For a manual build, install the same rule and reload udev:

```sh
sudo install -Dm644 data/70-seekey-input.rules \
  /etc/udev/rules.d/70-seekey-input.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=input
```

The `input` group is broader: every process running as a member can read all
keyboard and mouse events, including outside the active graphical session.
Use it only on systems where the session ACL is unavailable. Do not use
`chmod 644 /dev/input/event*`; it exposes events to every local user and is
reset when devices are recreated. See [[Troubleshooting]] for diagnostics.
