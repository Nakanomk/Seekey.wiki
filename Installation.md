# Installation

**Language:** **English** · [简体中文](Installation.zh-CN)

From a Seekey source checkout, run [the installer](https://github.com/Nakanomk/Seekey/blob/main/install.sh) as your desktop user. It installs Seekey, **not niri**. You do not need a compositor patch for flat bubbles or Bongo Cat; for optional optical bubbles see [[StackLife on niri]].

## Quick install

Choose one install location:

```sh
./install.sh                # user install (default) -> ~/.local/bin
# For a system install in /usr/local/bin instead: ./install.sh --system
```

Even `--user` may ask for `sudo` to install missing distribution packages or configure system-wide udev rules. If those are already managed for you, use `--no-deps --no-input`; that skips package installation and permission setup, not the build checks or live session guard.

## Options

| Option | Effect |
|---|---|
| `--user` | Install to `$HOME/.local` (default) |
| `--system` | Install to `/usr/local` (uses sudo) |
| `--no-input` | Skip input-device access setup |
| `--input-group` | Also grant persistent access through the `input` group |
| `--no-deps` | Don't try to install build dependencies |
| `--force` | Replace an existing `70-seekey-input.rules`, even if not marked as Seekey's; inspect it first |
| `--dry-run` | Print what would happen, make no changes |
| `--uninstall` | Reverse a previous install |
| `-h`, `--help` | Show help |

## What it does, step by step

1. **Detects your package manager** — pacman / dnf / apt / zypper / apk /
   xbps-install. For an unknown manager it prints the dependency list and
   asks you to install manually.
2. **Checks build dependencies**, including libinput ≥ 1.19, the Wayland client and scanner, and GLib resource tools. See [[Build from Source]] for package names.
3. **Builds** with `make -B PREFIX=…`, so translations are looked up under the chosen prefix.
4. **Installs** the binary, sample config, desktop settings entry, translations and the [Bongo Cat artwork license](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/LICENSE-MIT).
5. **Sets up input access** (unless `--no-input`):
   - Installs `/etc/udev/rules.d/70-seekey-input.rules`.
   - Uses the `uaccess` tag so logind grants the active local session an ACL
     for `/dev/input/event*`.
   - Keeps group `input` and mode `0660` in the rule as a compatibility
     fallback, but only adds your user to that persistent group when
     `--input-group` is explicitly requested.
   - Removes the old `99-seekey.rules` only if marked `# Seekey:` or `# seekey:`. An existing `70-seekey-input.rules` is kept unless `--force` is given. The script then reloads and triggers udev input rules.
6. **Prints desktop hints.** Actual positioning depends on the compositor and the available layer-shell support; see [[Compositor Compatibility]].

> The installer does **not** add an autostart entry. See [[Autostart]].

The script changes to its own source directory before building, so it can be
invoked by absolute path from another working directory. `--no-deps` disables
automatic package installation but still verifies every required tool and
library.

## Uninstall

```sh
./install.sh --uninstall          # default user install
# For a system install, use ./install.sh --system --uninstall instead.
```

This removes the installed files and Seekey-marked udev rules. Add `--no-input` to leave even those rules alone (for example, if another installation relies on them). Your config and `input` group membership are never removed.

## Input permissions

There are two independent gates:

1. **Device access.** The default [udev rule](https://github.com/Nakanomk/Seekey/blob/main/data/70-seekey-input.rules) requests a `uaccess` ACL for the active local session. A working ACL does not need a new group or a fresh login.
2. **Live capture authorization.** Seekey also needs systemd-logind or elogind (`org.freedesktop.login1`) to confirm that the session is local, active, unlocked and belongs to the running user. It accepts input only from that session's seat. If authorization is lost, Seekey closes the devices and clears pending input, visible history and pressed cat keys. A lock must be reported to login1; Seekey cannot recognize password fields or an unreported lock screen.

If a working login1 session cannot get an ACL, `--input-group` is an explicit **device-access fallback**, not a way around the second gate:

```sh
./install.sh --input-group
# Log out and back in only when the installer adds the group membership.
```

For a manual build, have your administrator review the linked rule and any existing rules before installing it under `/etc/udev/rules.d/70-seekey-input.rules`, reloading udev rules and triggering the `input` subsystem. `make install` does not do this.

The `input` group is broader: every process running as a member can read all
keyboard and mouse events, including outside the active graphical session.
Use it only on systems where the session ACL is unavailable. Do not use
`chmod 644 /dev/input/event*`; it exposes events to every local user and is
reset when devices are recreated. See [[Troubleshooting]] for diagnostics.
