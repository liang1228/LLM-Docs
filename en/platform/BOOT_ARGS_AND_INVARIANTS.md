# XRING O1 (`violin`) Boot-Args, Runtime Knobs & Hardware Invariants

> **Language**: [简体中文](../../platform/BOOT_ARGS_AND_INVARIANTS.md) | English

## 1. Core XNU Boot-Args (`board.toml [payload] kernel_args`)

| Argument | Default / Value | Purpose & Rollback |
| --- | --- | --- |
| `serial=3 debug=0x10a violin_ramoops=1` | Enabled | Routes XNU console to `0xA0040000` dual-ring `ramoops`; never enable physical `dwuart3@0xEC118000` (TrustZone external abort `ESR=0x96000010`) |
| `xring-wdt-kick=1` | Enabled | Feeds `DW_APB_WDT0@0xEC00C000` to cross XRING O1's 256 s hardware watchdog |
| `timebase-hz=<hz>` | Auto `38.4→24.0 MHz` | Virtual 24 MHz Mach timebase (`04-xring-o1-timebase-24mhz.patch`); pass `timebase-hz=0` to roll back |
| `vsync=120 vsync-fixed=1 early-retire=1` | Enabled | 120 Hz display cadence and low-latency presentation path |
| `touch-orient=4` | `4` | Y-axis flip for Novatek `NVT-36536` matching `3200×2136` landscape scanout |
| `kt_fixed_zones=120 use_contiguous_hint=0` | Enabled | Zone sizing for 32-kext `MH_FILESET` and 8 GiB XNU window |

## 2. USB Dual-CDC Diagnostics & Runtime Knobs (`diag.*` / `knob.*`)

- Diagnostic commands: `diag.ab`, `diag.hyplog`, `diag.audio.hw`, `diag.sensors`, `diag.top`, `diag.spi9`, `diag.bt`, `diag.fc_usb`.
- Runtime knobs: `knob.list` / `knob.set <key>=<val>` (e.g., `fc.usb_opt=0/1` to toggle FastCharge v2.2); never enable `usb.host=1` while debugging over USB CDC (switching to Host mode drops the CDC channel immediately).
- Safe reboot helpers: `reboot.bootloader` (Fastboot) and `reboot.android` (returns cleanly to untouched Android `slot a`).

## 3. Hardware & System Invariants

1. **GPU Page Tables & Mappings (`PRJ-068` / `PRJ-069`)**: LPAE entries must set `SH=3` (Inner Shareable); `IOConnectMapMemory64` must use `0x401u` (WriteCombine).
2. **Quad-Woofer Speaker Protection**: `XringAudio` v1.6 enforces `active_play_mask=0x2B`, `AMP_HPF_PCM_EN=1`, `WD_MODE=0`, and non-union 2-bundle HAL overlay (`ViolinAudioPlugIn.driver` + `BTAudioHALPlugin.driver`).
3. **Backlight Regression Guard**: Dual `KTZ8866A@0x11` requires `XringBacklightFixCore.h` without touching `0x08` bias bits.
4. **Keep `com.apple.locationd` Disabled**: Avoids the 24A446 `EXC_ARM_PAC_FAIL` 98% CPU spin loop; IMU rotation works independently.
5. **TrustZone MMIO Fences**: Never access `dwuart3@0xEC118000` or `UFS_SECURITY@0x0CC` (immediate external abort).
6. **Inactive `boot_b` Only**: Maintain a verified stock 96 MiB `boot_b` backup; never touch `boot_a`, `vendor_boot_a`, `xhee_a/b`, or GPT.
