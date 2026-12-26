> **2026-12-26:** the CLI/GUI (`iso.py`, `iso-gui.py`, `cli.py`, `gui.py`, `guimodel.py`) and `pyproject.toml` moved to `test_ArchIsoBuilder/tools` and `/packaging`; `src_ArchIsoBuilder` keeps the core, profiles and assets. See ESTRUCTURA.tex.

> **SPLIT LAYOUT (2026-12-25).** This project was split into three sibling repositories:
> `src_ArchIsoBuilder` (Python package, entry points, profiles, live assets), `doc_ArchIsoBuilder` (this
> one: README, LaTeX manual, archiso wiki copy, agent notes in `.opencode/`) and `test_ArchIsoBuilder`
> (unit tests and a root CMakeLists.txt that runs them with ctest). Old path -> new path:
>
> | old (single repo) | new |
> |---|---|
> | `src/`, `assets/`, `profiles/`, `iso.py`, `iso-gui.py`, `pyproject.toml` | `src_ArchIsoBuilder/` (same relative path) |
> | `README.md`, `docs/`, `.opencode/` | `doc_ArchIsoBuilder/` (same relative path) |
> | `tests/` | `test_ArchIsoBuilder/tests/` |
>
> Tests now: `cmake -S test_ArchIsoBuilder -B build && ctest --test-dir build` (see the header of its
> CMakeLists.txt for the external requirements). The rest keeps the old paths (historical). The ignored
> build outputs of the original (`build/`, `out/`, 97 GB of ISO work) were not part of the split.

# archIsoCreation

A small Python tool that renders an [archiso](https://wiki.archlinux.org/title/Archiso)
profile from the `14ARP10` desktop configuration and builds one live ISO with a
boot menu for two machines:

- **Lenovo IdeaPad 14ARP10** — AMD Ryzen 7 7735HS / Radeon 680M (`amdgpu`, RADV)
- **Acer Nitro AN515-57** — Intel i7-11800H + RTX 3050 (`i915`/`nouveau`, NVK)

The ISO boots into Sway as the unprivileged `live` user. It is a media
appreciation image: Firefox, fcitx5 and mpv, no creation tools. The source
configs stay in `14ARP10`; the tool snapshots only the files it needs.

Manual (APA, LaTeX): `docs/manual/` (build with `latexmk`).

## Requirements

- Arch Linux host (the builder uses the host `pacman` and `pacstrap`)
- `bash`, `pacman`, `unshare` with unprivileged user namespaces
- The rootless archiso toolchain is vendored under `build/toolchain/`
  (`mkarchiso` 91, `xorriso`, `mksquashfs`, `mkfs.fat`, `mtools`,
  `arch-install-scripts`). If it is missing, install `archiso` on the host
  (`sudo pacman -S archiso`) and point `--toolchain /usr` at it.
- `qemu-system-x86_64` and `edk2-ovmf` for local testing (optional)
- `gtk4` and `python-gobject` for the graphical front end (optional)
- About 12 GiB free space for the build tree and output

No root is needed for the build. The host `pacman` cache is used read-only;
packages are downloaded by the rootless `pacstrap` into the build tree.

## Usage

```sh
./iso.py doctor                 # check source, toolchain, free space
./iso.py profiles               # list profiles
./iso.py render --profile videos
./iso.py build  --profile videos
./iso.py verify --iso out/minerva-live-*.iso
./iso.py usb list
./iso.py usb burn --iso out/minerva-live-*.iso --device /dev/sdX
```

`build` renders and builds. `render` is useful to inspect the generated
archiso tree without a long build. `verify` extracts `airootfs.sfs` and the
boot files and checks the live user, locked root password, hooks, services and
machine entries. Defaults:

| path | meaning |
|---|---|
| `build/<timestamp>-videos/` | build root (source snapshot, rendered profile, work, logs) |
| `out/` | ISO, `.sha256`, `.json` manifest |
| `build/toolchain/` | vendored rootless archiso tools |
| `build/cache/pacman/pkg/` | persistent pacman package cache for rebuilds |

Useful flags: `--source /path/to/14ARP10`, `--build-dir DIR`,
`--out DIR`, `--toolchain DIR`, `--force` (ignore render validation).

### Graphical front end

`./iso-gui.py` opens a GTK 4 window with pages for Doctor, Profiles, Render,
Build, Verify and USB. It runs `iso.py` as a child process and streams the
combined output into the log pane, so the CLI and the GUI share one code path.
An editable install (`pip install -e .`) also provides `minerva-iso-gui`; the
non-editable package would lack the repository's `profiles/` and `out/`.

- Profile menus come from `profiles/*.toml`; Reload picks up new files.
- Cancel terminates the whole process group (long `mkarchiso` runs included).
- After a build, the ISO path is offered to Verify and USB.
- USB writes require typing the device path, reject mounted disks and use
  `pkexec` when the GUI is not running as root.

GTK dependencies are the Arch packages `gtk4` and `python-gobject`.

## What the image contains

- **Sway** with the 14ARP10 `base.conf` + machine output layout, minus the
  `swayidle` lock/suspend block (a movie must not lock the screen).
- **Waybar**, **foot**, **wmenu**, **pcmanfm**, **grim/slurp**, **swayosd**.
- **Firefox** on Wayland with VA-API enabled and the `userChrome.css` theme.
- **fcitx5** with the 14ARP10 group (US -> ES -> Pinyin -> DE -> BR), shared
  input state, `Mod4+i` / `Mod4+Shift+i` switching, English at startup.
- **mpv** with `vo=gpu-next`, `gpu-api=vulkan`, `gpu-context=wayland`,
  `hwdec=auto-safe`; `yt-dlp` for streamed URLs.
- **PipeWire/WirePlumber**, `pavucontrol`, `sof-firmware`, `alsa-ucm-conf`.
- **NetworkManager + iwd**, **BlueZ + Blueman** (Bluetooth audio).
- **udisks2/gvfs**, exFAT and NTFS for USB media.
- **Mesa + Vulkan**: `vulkan-radeon`, `vulkan-intel`, `vulkan-nouveau`,
  `vulkan-swrast` (QEMU/fallback), `intel-media-driver`.
- **badged** from the local `ownAurRepos` package, copied to `/usr/bin/badged`
  (the 14ARP10 sway config starts it).
- Linux firmware meta package plus `amd-ucode`/`intel-ucode`.
- `minerva-diagnostics.service` runs `minerva-selftest` once at boot and logs
  the machine, Vulkan/VA-API summary, mpv, PipeWire and NetworkManager state to
  the journal and the console (serial in QEMU).

## Boot flow

The systemd-boot menu is shown for 30 seconds (any key stops the countdown;
otherwise the default, Lenovo, boots). It contains both machines:

```
Acer Nitro AN515-57 (Intel + NVIDIA)
Lenovo IdeaPad 14ARP10 (AMD)          <- default
```

The menu order is systemd-boot's; Acer is above Lenovo, so press Up from the
default to select Acer. Use the labels, not the numeric prefixes.

Each entry appends `minerva.machine=<name>` to the kernel command line.
`/usr/local/bin/minerva-session` reads it, symlinks
`/etc/minerva/sway/<name>.conf` to `~/.config/sway/config`, sets
`WLR_RENDERER=vulkan` (override with `minerva.renderer=gles2` or `pixman`) and
starts Sway. If the first renderer exits quickly with an error, the script
retries `gles2`, then `pixman`; the session log is
`~/.local/state/minerva/session.log`. If no parameter is present, DMI detects
`*14ARP10*` / `*AN515-57*`; otherwise a generic layout with no machine-specific
outputs is used.

The drivers are all in the same image. The boot entry changes the output
layout and machine parameters, not the kernel module set. The systemd-boot
editor is enabled, so a broken renderer can be overridden by appending
`minerva.renderer=pixman` to the entry.

## Source and secrets

`14ARP10` is the source of truth and is read at build time. The renderer uses
an allowlist: `sway/generated`, `sway/base.conf`, `waybar`, `foot`, `gtk`,
`fcitx5`, `chrome/userChrome.css`, `user-dirs.dirs`. It never copies
`streamer/`, `.git/`, the full repo, or `~/.config/mpv/mpv.conf`.

`14ARP10/streamer/config.toml` contains a tracked app secret/auth token. The
build checks that those values do not appear in the rendered tree. Rotate them;
they are in git history.

## Testing

```sh
python -m unittest discover -s tests -v
./iso.py doctor
./iso.py render --profile videos
run_archiso -u -i out/minerva-live-*.iso   # from archiso, or qemu + OVMF
```

QEMU uses `vulkan-swrast`; if Sway cannot start with Vulkan there, boot with
`minerva.renderer=gles2`. Real hardware testing is still required for the
Lenovo panel and the Acer's NVIDIA-driven DP-2 output.

## Validated in QEMU

- UEFI boot from the ISO; both menu entries reached (Lenovo default, Acer
  selected with Up).
- Live autologin, Sway, Waybar, fcitx5, badged, swayosd, PipeWire/WirePlumber
  and foot running in the session.
- In QEMU the Vulkan renderer has no matching DRM device; `minerva-session`
  falls back to GLES2 and the session runs. Real hardware uses Vulkan.
- `./iso.py verify` passes: live user, locked root, sudoers mode, both sway
  layouts, Firefox/fcitx5 seeds, PipeWire socket, boot entries, ISO files.
- Hardware-specific Vulkan/VA-API, the Lenovo panel and the Acer DP-2/HDMI
  layout are not tested here.

## Limitations

- **UEFI only.** Secure Boot must be disabled; systemd-boot is unsigned.
- **No persistence.** Changes live in the RAM overlay and disappear on reboot.
- **No encrypted media.** The profile targets unencrypted local files; LUKS and
  VeraCrypt are intentionally out of scope.
- **Acer internal panel.** `acer.conf` disables `eDP-1` and uses `DP-2` +
  `HDMI-A-1`; booting the Acer without those monitors gives no output. That is
  the 14ARP10 layout; add a fallback machine if needed.
- **NVIDIA.** The Acer uses nouveau/NVK, not the proprietary driver. VA-API
  hardware decode is Intel; the NVIDIA output is display-only.
- The live user has an empty password (needed for `agetty --autologin`) and
  passwordless sudo. Root is locked. Do not use the image on untrusted
  hardware.
