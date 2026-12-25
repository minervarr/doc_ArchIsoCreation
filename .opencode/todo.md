# TODO

## M1: Build Minerva media ISO | status: completed

### T1.1: Scaffold Python tool | status: completed
- [x] S1.1.1: Create package, CLI, profile/machine TOML.
- [x] S1.1.2: Implement source snapshot and archiso profile renderer.
- [x] S1.1.3: Implement build wrapper, manifest, checksum, USB writer.
  - Guarded writer implemented; `usb list` and non-block-device rejection tested.

### T1.2: Render and build ISO | status: completed
- [x] S1.2.1: Render `videos` profile.
- [x] S1.2.2: Build final ISO with rootless mkarchiso (v8).
- [x] S1.2.3: Inspect ISO contents and manifest (verify passed).

### T1.3: Validate | status: completed
- [x] S1.3.1: QEMU UEFI boot test.
- [x] S1.3.2: Check sway/waybar/fcitx5/badged/PipeWire/foot in live session.
  - mpv/Firefox playback and audio hardware remain hardware-side checks.
- [x] S1.3.3: Document hardware test and USB burn (README).
  - Real USB burn and Lenovo/Acer hardware boot not performed here.

## M2: Add a GTK front end | status: completed

### T2.1: Implement the GUI | status: completed
- [x] S2.1.1: Add `iso-gui.py`, `src/archiso_creation/gui.py` and pure `guimodel.py`.
- [x] S2.1.2: Pages for Doctor, Profiles, Render, Build, Verify, USB; streaming log, cancel, copy/save/clear.
- [x] S2.1.3: Add the `minerva-iso-gui` script and a README section.

### T2.2: Verify | status: completed
- [x] S2.2.1: `python -m unittest discover -s tests -v` passes (19 tests).
- [x] S2.2.2: GTK window constructs under Wayland; all six pages and the profile list load.
- [x] S2.2.3: GUI Doctor and Render actions completed with live logs; Cancel reports `Cancelled.`; USB refresh reports the device count.
- [x] S2.2.4: Entry point parses from `pyproject.toml`; `iso-gui.py` is executable.
  - Full build, verify and USB burn are not run through the GUI here (long/root/hardware); their argv and output handling are unit-tested and the CLI paths were verified in M1.
