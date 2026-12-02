# Testing

**Language:** **English** · [简体中文](Testing.zh-CN)

## Run the tests

From the repository root, install the [build dependencies](Build-from-Source) plus `dbus-daemon`, `dbus-run-session`, `xvfb-run`/Xvfb and `xauth`. Use a private display and session bus; the GTK tests **do** map real windows. To avoid selecting an inherited Wayland display, choose the X11 backend for this run:

```sh
GDK_BACKEND=x11 xvfb-run -a dbus-run-session -- make check
```

The [Makefile](https://github.com/Nakanomk/Seekey/blob/main/Makefile) builds Seekey and three test programs. None needs permission to capture your keyboard or mouse.

| Program | What it exercises |
|---|---|
| `build/test_runner` | Unity suites for config and Matugen, TUI fields, labels and icons, styles, Bongo state, output memory, locks and previews. Input fixtures use libevdev without real devices; seat and login1 tests cover authorization and revocation, with a private bus and a fixture login1 service. The test build also links libudev and libinput. |
| [`build/test_input_overlay`](https://github.com/Nakanomk/Seekey/blob/main/tests/test_input_overlay.c) | Drives the poll worker with synthetic device events and exercises the production GTK rendering path without starting real capture. Checks visible bubbles, scroll counts, grouping and expiry, Fn actions, private typing, Bongo highlights, and clearing visible and queued state on revocation. Xvfb supplies the display; this is not a test of a real Wayland compositor. |
| [`build/test_privacy_settings`](https://github.com/Nakanomk/Seekey/blob/main/tests/test_privacy_settings.c) | GLib tests with a temporary HOME/XDG tree and private `GTestDBus`. Fixture overlay owners acknowledge, ignore or lack the privacy action. Tests distinguish a disk save from live confirmation, and exercise Start/Stop and launch arguments using the actual `--print-config` path. No display or input device is needed for this program. |

`make check` also checks `install.sh` syntax and the Chinese gettext catalog, and validates the desktop entry if `desktop-file-validate` is installed. The [CI workflow](https://github.com/Nakanomk/Seekey/blob/main/.github/workflows/ci.yml) forces a fresh `all` build, runs `make -B check` under `xvfb-run -a dbus-run-session --`, then invokes `scan-build --status-bugs make -B seekey`. It does not install a patched compositor.

## Adding a test

For a Unity case, define a `static void test_name(void)` function in the relevant `tests/test_*.c` file; assert an observable result. Add `RUN_TEST(test_name);` inside that file's `run_*_tests(void)`, between `UnityBegin(...)` and `return UnityEnd();`. See the [input suite](https://github.com/Nakanomk/Seekey/blob/main/tests/test_input.c). For a **new suite**, also add its source to `TEST_SRCS` and declare/call its runner in [`tests/test_main.c`](https://github.com/Nakanomk/Seekey/blob/main/tests/test_main.c), accumulating its failure count. The separate privacy program uses `g_test_add_func` or `g_test_add_data_func`, not Unity. Use synthetic input and private buses rather than recording physical keys or querying the host login.

## Optional niri tests

These are separate from `make check`. From the checkout:

```sh
python3 -B contrib/niri/test_installer.py
```

The installer tests use a temporary home to exercise release selection, refusal to overwrite foreign files, activation conflicts and switching back to stock. They do not install into your session.

For pixel checks, build Seekey with working `gtk4-layer-shell` and have a locally built, patched niri executable available. Put its `niri` command on `PATH` as well as passing the absolute executable path: the scene uses `niri msg`. The wrapper needs Xvfb, `xauth`, D-Bus tools, `bubblewrap`, `grim`, and Python with PyGObject/GTK 4, PyCairo and Pillow. Run **only** the outer wrapper:

```sh
bash contrib/niri/test-nested.sh /absolute/path/to/patched/niri
```

It creates private Xvfb, D-Bus and Wayland sessions, a disposable donor window and a device namespace with no `/dev/input`. The pixel checks compare flat and optical capsules, live palette changes, and **screen-capture** redaction: changing a capture-protected donor must not reveal it through glass in the captured image. That is not a claim about hiding it on the physical display. Do not run the Python pixel driver directly or use the wrapper's internal mode. See [StackLife on niri](StackLife-on-niri) for the supported setup.
