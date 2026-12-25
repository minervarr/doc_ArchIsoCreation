# Status

**Complete for the ISO deliverable and the GTK front end. Hardware burn/test remains user-side.**

GTK front end (2026-10-31):

- `./iso-gui.py` (GTK 4 / PyGObject) wraps `iso.py` with Doctor, Profiles,
  Render, Build, Verify and USB pages, streaming output and process-group cancel.
- 19 unit tests pass, including `tests/test_guimodel.py`.
- Wayland smoke tests: window and all pages construct; Doctor passed; Render
  completed in `/tmp/opencode/gui-render-smoke`; Cancel reported `Cancelled.`;
  USB refresh found 0 disks.
- Not exercised through the GUI: full ISO build, verify and USB burn
  (long/root/hardware). Command construction and summaries are unit-tested.

- Final ISO: `out/minerva-live-2026.10.31-x86_64.iso`
  - size: 2,378,469,376 bytes (2.3 GiB)
  - sha256: `0cf6deacad8dc59d1cb2e4a0725a5c9eae9041a96d78196f27692e4671114464`
  - source revision: `4d6d3e7` (clean)
- `./iso.py verify` passes: live user, locked root, sudoers, both sway layouts,
  Firefox/fcitx5 seeds, PipeWire socket, boot entries, kernel/initramfs/EFI.
- QEMU UEFI validation:
  - Lenovo default entry: autologin, Sway (GLES2 fallback in QEMU), Waybar,
    badged, swayosd, fcitx5, PipeWire/WirePlumber, foot; `getty@tty1` active.
  - Acer entry selected from the menu (Up): `minerva.machine=acer`,
    `acer.conf`, Sway running, same session services.
- Boot menu: 30s, default Lenovo, Acer above it (press Up), no firmware-reboot
  entry, editor enabled.
- Session fallback: Vulkan -> GLES2 -> pixman; log at
  `~/.local/state/minerva/session.log`. Real hardware should stay on Vulkan.
- USB writer guards tested (`usb list`, non-block-device rejection); a real USB
  burn and hardware boot are not performed here.

Limitations: UEFI only / Secure Boot off; no persistence; unencrypted media;
Acer `eDP-1` disabled (external monitors required); NVIDIA via nouveau/NVK;
Lenovo/Acer hardware Vulkan/VA-API and panel layouts untested.
