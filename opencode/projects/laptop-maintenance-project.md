# laptop-maintenance-project

## GOAL

Keep the HP EliteBook 845 G7 (Debian 13, i3/X11) input hardware working: no phantom pointer
movement, no stuck cursor, minimal permanent workarounds and each one documented and reversible.

## PROJECT SUMMARY

- 2026-12-11: Diagnosed "cursor jumps to top-left and sticks" on HP EliteBook 845 G7
  (`04F3:2A5F` ELAN2513 touchscreen reporting phantom contact at (0,0); it is an *absolute*
  device so it parks the pointer — mouse and touchpad were never at fault).
- 2026-12-11: Second, independent fault found: SYNA30B0 touchpad (`06CB:CE08`) exports two
  redundant REL "mouse mode" nodes; one streams phantom `REL_Y` at ~430 ev/s, pinning the
  cursor and making both mouse and touchpad look dead until reboot.
- 2026-12-11: Fixed both with libinput `LIBINPUT_IGNORE_DEVICE` udev rules (touchscreen fully
  ignored; only the REL-capable touchpad nodes ignored, ABS touchpad node kept).
- 2026-12-11: Rebooted. Mouse and trackpad good, touchscreen disabled — confirmed persistent:
  no ELAN/SYNA input devices in the current boot's `~/.local/share/xorg/Xorg.0.log`.
  Touchscreen disable is accepted as permanent (panel is not used on this machine).
- 2026-12-11: Project memory consolidated: this file is now the project's memory file and
  `~/project.md` is a symlink to it, per the global rule that memory files live under
  `~/dotfiles/opencode/projects/`.

## CURRENT STATE

Rules installed and active:

- `/etc/udev/rules.d/99-ignore-elan-touchscreen.rules`
- `/etc/udev/rules.d/99-ignore-syna-phantom-mouse.rules`

Tools `xinput`, `evtest`, `libinput-tools` are **not** installed; only `udevadm` is present.
Neither rule needs them.

## NEXT STEPS

- [ ] Confirm stability over a suspend/resume cycle (suspend/resume is the likely trigger for
      the stale i2c-hid contact state).
      the home-directory link for this project instead.

## TODO

- [ ] Fold or retire leftover session artifacts in `~`: `f.sh` (emergency rule-install script,
      `bash ~/f.sh` / `--undo`), `~/snowflake.log` (unrelated).
- [ ] If the jump ever returns, follow "If the jump still happens" below (pointingstick nodes,
      then amdgpu hardware-cursor test).
- [ ] Keep this file as the single record; do not re-create diagnosis notes in `~`.

---

## Appendix: hardware topology (observed)

- `uname -r` = `6.12.121+deb13-amd64`, Debian 13 (trixie), i3 on X11 (libinput driver).
- `/sys/class/dmi/id/product_name` = `HP EliteBook 845 G7 Notebook PC`, board `8760`.
- `ELAN2513:00 04F3:2A5F` — touchscreen, i2c bus `AMDI0010:02`, nodes `mouse0`, `event6`,
  plus extra HID report nodes `ELAN2513:00 04F3:2A5F UNKNOWN` (`event7`, `event8`).
  X attaches it as an absolute pointer; a phantom contact at (0,0) parks the cursor.
- `SYNA30B0:00 06CB:CE08` — touchpad, nodes `mouse1/2/3`, `event9/10/11`; two interfaces
  libinput tags as "Mouse Pointingstick" (relative, no ABS). ABS + `BTN_LEFT` node is the real
  touchpad.
- `Logitech Wireless Receiver Mouse` — `mouse4`, `event12`.
- Touchscreen and touchpad share the AMD i2c controller; i2c-hid devices are torn down and
  re-added on resume, a plausible trigger for stale contact state ("sometimes", not always).
- Not verified: an upstream HP bug report — trigger mechanism is inference; topology and X
  tagging above are direct observations.

## Appendix: installed udev rules

`/etc/udev/rules.d/99-ignore-elan-touchscreen.rules`:

```
SUBSYSTEM=="input", ATTRS{id/vendor}=="04f3", ATTRS{id/product}=="2a5f", ENV{LIBINPUT_IGNORE_DEVICE}="1"
```

`/etc/udev/rules.d/99-ignore-syna-phantom-mouse.rules`:

```
SUBSYSTEM=="input", ATTRS{id/vendor}=="06cb", ATTRS{id/product}=="ce08", ATTRS{capabilities/rel}=="3", ENV{LIBINPUT_IGNORE_DEVICE}="1"
```

Matching by vendor/product hits every node the device exports (event6/7/8, mouse0), not just
the one carrying the full name. The `capabilities/rel=="3"` clause on the touchpad rule keeps
the ABS touchpad node working.

Apply / re-apply:

```bash
sudo udevadm control --reload
sudo udevadm trigger --subsystem-match=input
```

Roll back:

```bash
sudo rm /etc/udev/rules.d/99-ignore-elan-touchscreen.rules      # touchscreen returns
sudo rm /etc/udev/rules.d/99-ignore-syna-phantom-mouse.rules    # phantom REL node returns
sudo udevadm control --reload && sudo udevadm trigger --subsystem-match=input
```

Reboot (or log out / in) for X to drop or re-attach the devices.

## Appendix: verification

```bash
for f in /sys/class/input/event*/device/name; do grep -q ELAN2513 "$f" && echo "${f%/device/name}"; done
udevadm info /dev/input/eventN | grep -i libinput        # expect LIBINPUT_IGNORE_DEVICE=1
grep -i ELAN2513 ~/.local/share/xorg/Xorg.0.log | grep -i 'Adding extended'   # expect nothing
```

Result of the last check on 2026-12-11 after reboot: no output (fix effective).

## Appendix: fallback and next suspects

Fallback (X level, disables all touchscreens):

```bash
sudo tee /etc/X11/xorg.conf.d/99-ignore-touchscreen.conf >/dev/null <<'EOF'
Section "InputClass"
    Identifier "Ignore ELAN2513 touchscreen"
    MatchIsTouchscreen "on"
    Option "Ignore" "true"
EndSection
EOF
```

If the jump still happens after both rules:

1. The two SYNA nodes libinput tags "Mouse Pointingstick" (`event10`, `event11`) — relative
   devices, so a fault moves the pointer by bogus deltas instead of parking it.
   Capture with `sudo libinput debug-events` while it happens.
2. amdgpu hardware-cursor bug — test: if the pointer *image* is stuck top-left but clicks land
   where the pointer logically is, input is healthy and the cursor plane is at fault; force a
   software cursor in X.

Also note: both i2c-hid devices disappearing and reappearing in the X log is normal resume
churn, not evidence of a USB fault.
