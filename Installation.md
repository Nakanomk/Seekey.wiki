# Installation

**Language:** **English** · [简体中文](Installation.zh-CN)

Run the [source installer](https://github.com/Nakanomk/Seekey/blob/v0.3.3/install.sh) as your desktop user. It builds Seekey and installs the settings menu; it does not grant input access or replace your compositor. For a manual build, see [[Build from Source]]. Flat bubbles and Bongo Cat do not need the optional [[StackLife on niri]] port.

## Quick install

From the [v0.3.3 source](https://github.com/Nakanomk/Seekey/releases/tag/v0.3.3) directory:

```sh
./install.sh                # user install (default) -> ~/.local/bin
# For a system install in /usr/local/bin instead: ./install.sh --system
```

Choose **Open settings** on the Seekey desktop entry, or run this after the default user install:

```sh
"$HOME/.local/bin/seekey" --xdg --config-gui
```

The settings editor and its synthetic preview work without raw input access. Even a user install may ask for `sudo` to install missing dependencies or remove an unmodified rule from an older Seekey install. Use `--dry-run` to see the actions first.

## Options

| Option | Effect |
|---|---|
| `--user` | Install to `$HOME/.local` (default) |
| `--system` | Install to `/usr/local` (uses sudo) |
| `--no-input` | Do not inspect or remove old Seekey input rules |
| `--no-deps` | Don't try to install build dependencies |
| `--dry-run` | Print what would happen, make no changes |
| `--uninstall` | Reverse a previous install |
| `-h`, `--help` | Show help |

## What it does, step by step

1. **Checks build dependencies**, including libinput ≥ 1.19, the Wayland client and scanner, and GLib resource tools. It can install missing packages on supported distributions; see [[Build from Source]] for package names.
2. **Checks for obsolete rules** from older Seekey installs unless you pass `--no-input`. It never installs a new rule or grants input access.
3. **Builds** for the selected prefix, so translations are looked up in the right directory.
4. **Installs** the binary, sample config, desktop settings entry, translations and the [Bongo Cat artwork license](https://github.com/Nakanomk/Seekey/blob/main/data/bongocat/LICENSE-MIT).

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

This removes the installed files and performs the same old-rule cleanup as an install. Add `--no-input` to skip that cleanup. Your config and group memberships are left alone.

## Input permissions

Want to show real input? You need **both**:

1. **Read access granted independently by the OS.** Seekey doesn't install a udev rule, change ACLs or add you to a group. If access is unavailable and you need live input, ask your administrator about local policy. Don't run Seekey as root, make the devices world-readable or join `input` as a quick fix; broad device access also lets other programs read your keystrokes.
2. **An authorized session.** Start from your own graphical login. systemd-logind or elogind (`org.freedesktop.login1`) must verify **the capture process's own** active, unlocked, local session and the device's seat. A session ID in the environment cannot authorize a sessionless process. If authorization is lost, Seekey closes its devices and clears queued input, visible content and held cat keys. Your desktop must report locking to login1; Seekey can't detect password fields or an unreported lock.

If the preview works but the real overlay doesn't show input, see [[Troubleshooting]].

## Upgrading from v0.3.2 or earlier

1. **Check local rules.** `install.sh` removes only exact shipped copies of `/etc/udev/rules.d/70-seekey-input.rules` or `/etc/udev/rules.d/99-seekey.rules`; the old options `--input-group` and `--force` are no longer accepted by the installer. It leaves modified rules, symlinks and group memberships alone. `--no-input` skips even this check. Review custom rules with your administrator instead of deleting them by filename.
2. **Use your package manager for packaged rules.** If a copy is also under `/usr/lib/udev/rules.d/`, upgrade to a package that no longer ships it or remove the old package through the package manager. v0.3.3 is a GitHub release, not an AUR update.
3. **Reboot once the obsolete rules are gone.** Removing a rule doesn't necessarily clear ACLs on existing devices, and reloading udev or removing an ACL won't close another program's existing input handles. A reboot closes those handles and recreates device nodes under current policy. Other OS rules, ACLs and group memberships can still grant access.
