# Mission — Minerva media ISO

Goal: a Python tool that renders an archiso profile and builds a single USB-bootable
Arch Linux live ISO with a boot menu for two machines:

- `lenovo` — Lenovo IdeaPad 14ARP10, AMD Ryzen 7 7735HS / Radeon 680M
- `acer` — Acer Nitro AN515-57, Intel i7-11800H + RTX 3050 (nouveau)

Scope: media appreciation. Sway + Waybar + Firefox + fcitx5 + mpv. No creation tools.
Unencrypted local media only. No persistence. UEFI only for the first image.

Source of truth for desktop configs: `/home/nerio/code/vacamu/14ARP10`
Git revision: `4d6d3e76e42b76716086239271c60c22fb8c6e1a` (clean at render time).

Final ISO: `out/minerva-live-2026.10.31-x86_64.iso`
SHA256: `0cf6deacad8dc59d1cb2e4a0725a5c9eae9041a96d78196f27692e4671114464`
Build: `build/20261031-videos8`
Toolchain: rootless archiso 91 under `build/toolchain`; package cache in
`build/cache/pacman/pkg`.

GTK front end (new, 2026-10-31):
- `./iso-gui.py`; UI in `src/archiso_creation/gui.py`, pure command/format helpers
  in `guimodel.py`, tests in `tests/test_guimodel.py`.
- Thin subprocess wrapper around `iso.py`; output streams to a bounded log
  buffer, Cancel kills the whole process group.
- Pages: Doctor, Profiles, Render, Build, Verify, USB. USB requires typing the
  device path and uses pkexec when not root.
- Verified with real Doctor/Render actions on Wayland plus UI, cancel and USB
  refresh smoke tests. No full build/verify/burn through the GUI.

Design notes:
- One ISO, two systemd-boot entries; `minerva.machine=` chosen at boot.
- All GPU drivers in one image (amdgpu/RADV, i915 + nouveau/NVK).
- `minerva-session` tries Vulkan, then GLES2, then pixman; session log in the home.
- 30s boot menu, Lenovo default, Acer above it; editor enabled; no firmware reboot.
- Live user `live`, empty password for autologin, NOPASSWD sudo; root locked.
- `badged` copied from `ownAurRepos`; `streamer/` and its secrets never copied.
