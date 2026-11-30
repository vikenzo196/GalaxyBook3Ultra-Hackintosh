# Samsung Galaxy Book3 Ultra (NP964XFH) – macOS Tahoe Hackintosh

OpenCore EFI and notes for the **Samsung Galaxy Book3 Ultra (NP964XFH)** running **macOS Tahoe 26.7.3 (25G342)**, with the Intel Iris Xe driving the internal 2880x1800 OLED at 120 Hz.

> Stable for daily use. No serial numbers are included: generate your own SMBIOS values (see Installation).

## Hardware

| | |
|---|---|
| CPU | Intel Core i9-13900H (6 P-cores + 8 E-cores, 20 threads) |
| iGPU | Iris Xe, device ID 0xA7A0 |
| dGPU | NVIDIA RTX 4070, powered off (`SSDT-dGPU-Off` v8: the GPU and then its root port in D3hot, then the firmware's own power-off with the link in L2/L3 and the slot clock and power off, in Linux's order). macOS has no driver for it |
| Display | Samsung ATNA60CL03 OLED, 2880x1800 @ 120 Hz, eDP 1.4 with DSC |
| Wi-Fi / BT | Intel AX211 |
| Audio | Realtek ALC298 (subsystem 144D:C1CC) + 4 Samsung smart amps |
| Trackpad | I2C precision touchpad (IMG4100) |
| Fingerprint | EGIS ETU905A80-E (USB 1c7a:05a1) |

## Status

**Working**
- Graphics acceleration on the internal OLED at full resolution and **120 Hz** (Metal 2, hardware video decode), using a
  [WhateverXe fork](https://github.com/vikenzo196/WhateverXe) that keeps the firmware-trained eDP link and its DSC setup
- Clean boot and shutdown, with no white bands during the handoff (see Fixes)
- **System sleep without S3** with [S0ixSleep](https://github.com/vikenzo196/S0ixSleep): closing the lid or idle sleep;
  wake on lid open (also when the embedded controller misses its lid event), any key or the power button, display
  back in about 2 s with no flashes; fans and power LED off; **about 0.8 W for the whole laptop while asleep** (an
  8-hour night took 8 % of the battery, about 1 % per hour), with the CPU package in PC10 (NVMe link in PCIe L1.2 and
  display engine in DC5 during the sleep); clean shutdown at 10 %, after a second reading
- **Opening the lid powers the laptop on** after a macOS shutdown, as after a Windows one (see Fixes)
- Display sleep / wake, brightness slider and Fn+F2/F3 keys
- **External monitor over USB-C** (DP alt mode), tested with a Dell WD19 dock: one monitor, extended or mirrored,
  plugged at boot or hot-plugged, with the dock's USB and Ethernet. MST docks run in SST mode, so one external monitor
- Correct colors from the login window (display profile, see Fixes)
- Trackpad as a precision touchpad with gestures; **moving a finger wakes the display**, even after a long sleep
- Keyboard backlight: turns off and on with the display, level 0–3 from the command line, with [GalaxyBookKbd](https://github.com/vikenzo196/GalaxyBookKbd) (user-space part also in `extras/keyboard-backlight/`)
- P/E-core aware scheduling ([IntelHybridCores](https://github.com/rodgod-rr/IntelHybridCores)): background work runs on the E-cores
- CPU boost (single core ~4.8 GHz with XE-PM); unused PCI functions put in D3; about 4.6 W of package power at idle
  with the screen on (Ice Lake CPUID spoof, see Fixes)
- Wi-Fi (itlwm, patched for a network-switch panic, see `patches/`)
- Bluetooth (AX211 on internal port HS10, lshbluesky's Tahoe fork of IntelBluetoothFirmware + IntelBTPatcher)
- Audio (ALC298 + amplifier init); optional Dolby-derived EQ, see `audio/`
- Internal microphone via [TGLDmic](https://github.com/lamjiidii1/TGLDmic) (Raptor Lake-P support from
  [PR #1](https://github.com/lamjiidii1/TGLDmic/pull/1)), including Siri; Core Audio plug-in in `audio/TGLDmic/`
- Apple Music, through a small sandbox wrapper (`extras/apple-music/`)
- Continuity over Bluetooth: Handoff and Universal Clipboard
- AirPlay to the Mac (iPhone or iPad screen mirroring), with the WindowServer YUV patch of the fork

**Limits / known issues**
- Sleep is not real S0ix: the firmware has no S3 and macOS has no Modern Standby, so S0ixSleep keeps the CPU in its
  lowest state while devices are powered down by their drivers. The package reaches PC10 (~0.2–0.3 W), but the
  chipset never enters S0i2.0 (SLP_S0) under macOS, although Linux does on this laptop. What has been ruled out is in
  [S0ixStandby#7](https://github.com/labrouss/S0ixStandby/issues/7)
- Hibernation does not work (macOS falls back to S3, which resets the laptop)
- Battery life: about 15–16 W at idle, so roughly 3.5 h (measured before the Ice Lake spoof, which saves about 2 W of
  package power). The package stays in PC2/PC3 with the screen on, as it does on Windows with the vendor drivers: this
  is a platform limit. Dark mode saves about 1 W on the OLED.
- Scrolling in heavy apps (App Store, WhatsApp) has occasional hitches at 120 Hz. Instruments attributes them to the
  apps' own main-thread work, not to the GPU or the driver
- The animated lock-screen wallpaper has occasional micro-stutter: WindowServer is close to the 8.3 ms budget at 120 Hz
- AirPlay from the Mac to a TV: the TV stays on the first frame (the hardware H.264 encoder crashes in Intel's
  video driver after the first frame, in the low-latency mode AirPlay uses)
- Keyboard backlight key (Fn+F9) does nothing: the level is set from the command line
- The EC sometimes reports a wrong, much too low battery charge after a wake or at boot, for a few seconds or for more
  than 10 minutes. `SSDT-BATFIX` keeps it off the screen and the sleep daemon ignores it (see Fixes); a real drop still
  shows within a few minutes
- macOS updates: the WindowServer YUV patch in the fork only applies to the macOS builds it knows (now 25G342).
  After an update it stays off until the fork learns the new build: until then use a static lock-screen wallpaper
  and avoid AirPlay to the Mac
- AirDrop, Apple Watch unlock, Instant Hotspot: no AWDL with itlwm

**Not supported (no driver available)**
- Webcam (Intel IPU6 MIPI)
- Fingerprint reader: firmware 9050.1.2.33 keeps prints in a protected store; see
  [hack-touchid#15](https://github.com/hackintosh-user/hack-touchid/issues/15)
- RTX 4070: no NVIDIA driver exists for macOS after Kepler. It stays powered off to save battery

## Fixes

| Problem | Fix |
|---|---|
| No acceleration / black panel on the DSC OLED | WhateverXe fork with `-wex-edp-keep -wex-edp-dsc`: keep the GOP's trained eDP link and DSC/joiner configuration instead of retraining. The official build stops at the Type-C hook gate on this board ([WhateverXe#43](https://github.com/b00t0x/WhateverXe/issues/43)) |
| External monitor detected but black (USB-C dock) | The fork hides the dock's MST capability (SST mode) and keeps CDCLK running when an output is added next to the kept eDP pipe. Before, both refusals faulted every later output operation ([WhateverXe fork 0.8.3-gb3u.2](https://github.com/vikenzo196/WhateverXe/releases/tag/0.8.3-gb3u.2)) |
| White bands for ~1 s at boot and 2–3 s at shutdown | The native framebuffer switches the primary plane to Y-tiling while it still scans out the linear firmware image. The fork keeps the plane dark in those windows ([WhateverXe#189](https://github.com/b00t0x/WhateverXe/issues/189)) |
| ~10 s pause at the progress bar during boot | `gfxrst=4`: skip the slow copy of the firmware image through an uncached mapping |
| OLED brightness did nothing / flashed | The panel only answers the VESA DPCD interface (11-bit level, DPCD 0x724..0x726); `-wex-edp-auxbl` in the fork, plus `SSDT-PNLF` |
| Fn+F2/F3 did nothing | `SSDT-BRTKEYS` plus a DSDT rename send the EC brightness events to BrightnessKeys |
| Colors change a few seconds after login | The display profile was set for one user only. Set it for all users (ColorSync, "any user" scope) and keep Accessibility → Display contrast at 0. A non-zero contrast also shows a "Display contrast increased" popup at every login |
| Trackpad only woke the display with a click | VoodooI2CHID declares user activity on touch ([VoodooI2CHID#83](https://github.com/VoodooI2C/VoodooI2CHID/pull/83)). VoodooI2C, its plug-ins and VoodooI2CHID in this EFI are built **together** from one tree: never swap only the HID kext |
| Background work running on the P-cores | IntelHybridCores (mode 2) with CpuTopologyRebuild `ctrsmt=off` (`ctrsmt=full` disables its scheduler). Background package power drops by 18–33% |
| Low single-core clocks | XE-PM (`-wex-pm`) in the fork: HWP rescale on hybrid P-cores, EPP 0 |
| Idle package power about 6.6 W with the screen on | Ice Lake CPUID spoof (`Kernel > Emulate > Cpuid1Data` `E5060700`): about 4.6 W at the same performance. XCPM then uses HWP package control, which XE-PM follows since [0.8.3-gb3u.6](https://github.com/vikenzo196/WhateverXe/releases/tag/0.8.3-gb3u.6) (before, the P-cores stayed capped at about 4.2 GHz) |
| Kernel panic when switching Wi-Fi networks | Patched itlwm, see `patches/itlwm` ([itlwm#1078](https://github.com/OpenIntelWireless/itlwm/pull/1078)) |
| Full-screen video crashed WindowServer | WindowServer YUV patch in the fork (YUV layers composited by Metal instead of GVA). Do **not** disable it with `-wex-ws-gva`: the lock-screen wallpaper video then hangs the GPU |
| Speakers sound thin compared with Windows | EQ derived from Samsung's Dolby tuning for this model, see `audio/` |
| Opening the lid powered the laptop on after a Windows shutdown, not after a macOS one | Before S5 the firmware's `GPTS` tells the SMI handler to arm power-on-by-lid only when the Samsung Windows driver has set `\_SB.SCAI.DVLD`. `SSDT-S2QPTS` (version 4) sets it on macOS for shutdown only and calls the original (DSDT rename `GPTS` → `XGPT`) |
| Sleep reset the laptop (no S3 in the firmware) | [S0ixSleep](https://github.com/vikenzo196/S0ixSleep) replaces macOS's final S3 entry with a low-power wait, with its daemon (`extras/s0ixsleep/`). `SSDT-S2QPTS` plus two DSDT renames (`QPTS`/`QWAK` → `XPTS`/`XWAK`) tell the EC about Modern Standby instead of S3 (fans and LED off, keyboard alive after wake) and keep the lid state honest after timer wakes. The fork with `-wex-s0ixsleep` keeps the kept eDP dark through the sleep and resets the GT from S0ixSleep's wait hook |
| CPU package stuck in PC3 during sleep (~1.5 W) | Two causes. The NVMe link stayed in plain L1 (macOS never enables L1 PM Substates), which keeps the clock request asserted: S0ixSleep's `SLEEP_L12=00:06.0` puts it in PCI-PM L1.2 during the sleep (`AWAKE_L12=1`: ASPM L1.2 while awake too). The display engine stayed on: the fork with `-wex-dc5sleep` turns the eDP chain off and enters DC5 during the sleep ([0.8.3-gb3u.4](https://github.com/vikenzo196/WhateverXe/releases/tag/0.8.3-gb3u.4)). Package now ~0.2–0.3 W in PC10, whole laptop ~0.8 W |
| Battery percentage dropping after a wake (for example 62 % → 39 % in an hour of sleep, or 0 %) and staying wrong for minutes | The EC reports a wrong remaining capacity with the voltage of a well charged battery. `SSDT-BATFIX` (DSDT rename of `BAT1._BST` → `XBST`) holds a drop of more than 500 mAh until it is believable, and S0ixSleep's `LOW_BATTERY_MV=15300` keeps the battery guard from shutting down on it ([S0ixSleep 0.1.8](https://github.com/vikenzo196/S0ixSleep/releases/tag/0.1.8)) |
| Bottom of the brightness slider almost black on the OLED | `wex-edp-auxbl-min=96` in the fork ([0.8.3-gb3u.5](https://github.com/vikenzo196/WhateverXe/releases/tag/0.8.3-gb3u.5)): the slider starts at panel level 96 instead of 7 |
| No sound after adding kexts (AppleALC did not attach to AppleHDA) | Lilu's pool for function wrappers (4 KB) runs out with the ~170 wrappers of the WhateverXe fork. This EFI's Lilu is 1.7.3 built with a 16 KB pool: `patches/Lilu/lilu-16k.patch` |

The modified WhateverXe source is at <https://github.com/vikenzo196/WhateverXe> (branch `fb-norefresh`: upstream 0.8.3
plus this laptop's eDP DSC/AUX backlight, XE-PM, GPU-reset, WindowServer YUV, boot/shutdown handoff, USB-C output,
DC5 sleep and PSR1 work).
`WhateverXe-dsc.kext` in this EFI is built from it.

## Installation

1. Take `BOOTx64.efi` and the base layout from the official [OpenCore release](https://github.com/acidanthera/OpenCorePkg/releases); this repo only ships `EFI/OC`.
2. Copy `EFI/OC` next to it.
3. Generate your own SMBIOS (for example with GenSMBIOS) for `MacBookPro16,2` and fill in `PlatformInfo > Generic`: `SystemSerialNumber`, `MLB`, `SystemUUID`, `ROM` (6 bytes, for example your Mac's `en0` address). They are set to `CHANGE_ME` / `CHANGE` here.
4. Install [WhateverXe Graphics 0.4.4](https://github.com/b00t0x/WhateverXe-Graphics/releases) in macOS (TGL driver kexts in `/Library/Extensions`, `AppleIntelTGLCompat` 0.8.1).
5. Sleep: install the daemon from the [S0ixSleep release](https://github.com/vikenzo196/S0ixSleep/releases) (`sudo ./scripts/s0ixsleep-setup.sh install`: the kext is already in this EFI, so it only adds the daemon), then
   copy this laptop's settings over it: `sudo cp extras/s0ixsleep/s0ixsleep.conf /usr/local/etc/` and reboot. Without the
   daemon, sleep stays disabled.
6. Optional user-space parts: keyboard backlight (`extras/keyboard-backlight/install.sh`), microphone plug-in (`audio/TGLDmic/install-hal.sh`), Apple Music wrapper (`extras/apple-music/`).
7. Keep a second OpenCore on a USB stick as a fallback. If it lacks `SSDT-PNLF`, brightness stays at minimum.

Notes:
- `ACPI/DSDT.aml` is a patched dump of this laptop's firmware table (`_OSI` → `XOSI`, EC brightness rename, `QPTS`/`QWAK`/`GPTS` → `XPTS`/`XWAK`/`XGPT` for `SSDT-S2QPTS`, `BAT1._BST` → `XBST` for `SSDT-BATFIX`). It depends on the BIOS version: replace it with your own patched dump if yours differs. The sources of `SSDT-S2QPTS` and `SSDT-BATFIX` are in the [S0ixSleep Samsung example](https://github.com/vikenzo196/S0ixSleep/tree/main/acpi/examples/samsung-galaxy-book3).
- `ACPI/SSDT-S0IXIDLE.aml` is in `ACPI > Add` but disabled: it switches macOS to Deep Idle sleep (experimental in
  S0ixSleep 0.1.7+, no gain on this laptop so far). Leave it off.
- `HibernationFixup.kext` is still in `Kexts` but disabled (left from the hibernation tests, which failed: macOS falls back to S3).
- OpenCore boot-args are applied from `config.plist` at every boot (NVRAM Delete + Add). Change them there, not only with `nvram`.
- The picker timeout is 1 s: press any key to stop it. File logging is off (`Misc/Debug/Target = 3`; 67 turns it back on).

## Credits

Acidanthera (OpenCore, Lilu, VirtualSMC, AppleALC, WhateverGreen and friends), b00t0x (WhateverXe, WhateverXe Graphics),
the NootedGreen authors, the VoodooI2C and VoodooPS2 teams, OpenIntelWireless (itlwm, IntelBluetoothFirmware) and
lshbluesky (Tahoe Bluetooth fork), rodgod-rr (IntelHybridCores), lamjiidii1 (TGLDmic), USBToolBox, labrouss and the contributors of
[S0ixStandby](https://github.com/labrouss/S0ixStandby) (HPET comparator fix, Deep Idle), and the authors of
Linux's `samsung-galaxybook` driver (protocol used by GalaxyBookKbd).

## License

The files written for this repository (the OpenCore `config.plist`, the ACPI sources, GalaxyBookKbd, the notes and the
scripts under `audio/` and `extras/`) are released under the [MIT License](LICENSE).

That license does not cover the bundled third-party binaries (kexts, OpenCore, drivers, firmware) or the patches
under `patches/`. Each of those keeps the license of its upstream project: see [THIRD-PARTY.md](THIRD-PARTY.md).
