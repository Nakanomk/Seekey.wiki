# StackLife on niri

**Language:** **English** · [简体中文](StackLife-on-niri.zh-CN)

**You do not need the niri patch to use Seekey.** Ordinary [installation](Installation) leaves your compositor alone. Stock niri can anchor flat capsule bubbles with layer-shell. The optional port on Seekey `main` is for people who want the glass to refract the actual windows behind those bubbles. It is a source build of niri, not a theme, a plugin, or a feature promised by the stable Seekey package.

![StackLife capsules over a test window](https://raw.githubusercontent.com/Nakanomk/Seekey/main/docs/images/bubbles-stacklife.png)

*Patched niri rendering synthetic input over a private test window, not a capture of a user's desktop.*

## What the compositor draws

The port reproduces the resting optical material from [StackLife](https://github.com/Nakanomk/StackLife): `StackLifeSurface.kt` defines the surface, `DockLens.kt` the rounded lens, and `GlassLight.kt` the light. niri samples the already-composed scene **below** the Seekey layer, blurs and refracts it, and adds the shadow and two rim lights. This is the static optical path, not the Android UI, motion, or a wallpaper painted by Seekey.

Seekey still draws the labels. The [private Wayland protocol](https://github.com/Nakanomk/Seekey/blob/main/protocols/seekey-stacklife-v1.xml) carries geometry, color and opacity, not key codes or labels, and has no way to return pixels to Seekey. The [isolated screenshot test](Testing) checks that windows excluded from screen capture do not leak through the lens **in that capture**. This does not hide those windows on the physical display or make visible key labels private.

Use `visual-mode=bubbles` with layer-shell active and `[style] liquid-glass=true` (the defaults request this path). Stock niri, a different compositor, a normal fallback window, `--no-liquid-glass`, high contrast or power saver leave bubbles flat. Bongo Cat is a different renderer. For the flat radius, tint and fill/outline controls, see [Themes and Icons](Themes-and-Icons).

## Choosing what runs at your next login

Start with a working distribution niri session and the [niri build dependencies](https://niri-wm.github.io/niri/Getting-Started.html) and [Seekey build dependencies](Build-from-Source). The helper needs Rust/Cargo, Git, Bash, GNU patch/coreutils, GNU make, gettext, Python 3.11.4+ with `tomllib` and tar extraction filters, and curl for downloads. Allow space for a release build. From the root of a cloned Seekey `main` checkout, **as your desktop user, not root**:

1. **Inspect first** — `bash contrib/niri/install.sh status` shows the distribution binary, retained build and ownership of the public launch links. Read the links as well as the generation name: this describes *future launches*, not the current compositor.
2. **Opt in** — `bash contrib/niri/install.sh install` builds Seekey and patched niri together. Only after the build, binary version and configuration checks succeed does it select a new generation. It does not overwrite a foreign file or drop-in. An ordinary user-prefix installation may already own `~/.local/bin/seekey` or the desktop entry; resolve the conflict yourself rather than forcing adoption. `--adopt-legacy` is only for the recognized older port layout.
3. **After a distribution upgrade** — `bash contrib/niri/install.sh update` checks the distribution binary again and rebuilds. Invoke it from an updated Seekey checkout to pick up newer patch sources as well. If matching, patching, building or validation fails, the previous selection stays in place. If the patch no longer applies, use stock niri until it is updated.
4. **Use stock launch paths again** — `bash contrib/niri/install.sh stock` removes only this helper's activation links. It leaves the stored generations and `current` selector intact. `rollback` is an alias for `stock`, **not** a switch to a previous custom build.

Generations live under `${XDG_DATA_HOME:-$HOME/.local/share}/seekey-stacklife-releases`. User links select `niri`, `seekey`, the Seekey desktop entry and a user `niri.service` drop-in; the distro package is untouched. Shells must find `~/.local/bin` before `/usr/bin` to use the managed commands. The helper does not grant device access, change Seekey settings or niri configuration, or restart services. Device permissions and the active, unlocked local login1 session/seat checks still apply. If a persistent user service manager needs to reread the drop-in, use `systemctl --user daemon-reload` **without restarting niri**, then use the selected launch path at your next normal login.

## Which source gets built?

The default identity comes from **`/usr/bin/niri --version`**, never whichever `niri` comes first in `PATH`. The port's pinned source baseline is 26.04. Without an explicit revision or archive, if the package reports a commit different from the saved or baseline pin, the helper resolves only the exact official release tag for that version. Its full commit must match the hash reported by the package. It never guesses `HEAD`, `main` or “latest”. A match identifies the upstream source; it does not reproduce downstream private patches or guarantee the port will build on a later release.

If the tag cannot be verified, or a new/changed package binary reports no reliable commit, check its trusted build recipe. Supply the matching full `--revision` **and** trusted archive `--sha256`; a checksum computed from an untrusted download does not establish provenance. A previously verified pin can be reused for the same unchanged hashless package binary. For exact pinning, offline archives, Cargo/Skia options and recovery, use the [installer manual](https://github.com/Nakanomk/Seekey/blob/main/contrib/niri/README.md).

## Sources and licenses

Seekey itself is [MIT](https://github.com/Nakanomk/Seekey/blob/main/LICENSE); the separately built [niri compositor is GPLv3](https://github.com/niri-wm/niri/blob/main/LICENSE). The [port's source and license notice](https://github.com/Nakanomk/Seekey/blob/main/contrib/niri/licenses/StackLife-optics-NOTICE.txt) credits Miuix, the BiliPai/Kyant0 lens lineage, and the AndroidX Compose shadow procedure (Apache-2.0), plus rust-skia (MIT) and native Skia (BSD-3-Clause). These notices and licenses accompany the port; they are not replaced by Seekey's MIT license.
