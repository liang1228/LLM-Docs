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
| `violin_sched_policy=1` / `violin_x925_1t=1\|0` | `policy=3` / `1` | `07-xring-o1-sched-x925.patch`: `sched_clutch` `policy=3` (X925 `cpu8..9` 1T routing with `UT/BG` isolated to `E` cores `cpu0..3`); pass `=0` to roll back |
| `violin_ssbs=1\|0` / `violin_crypto=1\|0` / `violin_ccidx=1\|0` | Enabled (`1`) | `06-xring-o1-bcm2837-perf.patch`: `arm64e` SSBS/CRYPTO and 64-bit CCIDX (exposing 16 MiB DSU LLC); each has a `=0` kill switch |
| `violin_idle_tlb=core\|all` / `violin_idle_pop=1\|0` / `violin_io_flush_skip=1\|0` / `violin_ui_tg=1\|0` | `core` / `1` | `06-xring-o1-bcm2837-perf.patch`: per-core idle TLB invalidation, E-core wake preference, I/O flush skip, and `backboardd`/`SpringBoard`/`WindowServer` UI `thread_group` |
| `cryptex-vfs-disable=1` | Off by default | Rollback switch for `09-xring-o1-cryptex-vfs-shared-region.patch` (`kern.dyld_flags` bit 3 clear & non-union `bindfs` Cryptex shared cache) |
| `bt-disable=1` / `shub-disable=1` | Off by default | Rollback switches for `XringBt` (v2.7a) and `XringSensors` (v2.4 SensorHub PL320 IPC) |

## 2. USB Dual-CDC Diagnostics & Runtime Knobs (`diag.*` / `knob.*`)

- Diagnostic commands: `diag.ab`, `diag.hyplog`, `diag.audio.hw`, `diag.sensors`, `diag.top`, `diag.spi9`, `diag.bt`, `diag.fc_usb`, `diag.perf120`, `diag.wave30c`, `diag.wave30e`, `diag.wave30h`.
- Runtime knobs: `knob.list` / `knob.set <key>=<val>`:
  - Wave 3 defaults enabled on real silicon: `vcodec.d5500=1`, `bt.enable=2` (`READY(15)`), `sensors.shub=1` (`rot=3`), `perf120.v95_ddr=1` (9600 Mbps DDR / 1594 MHz L3 / 1200 MHz GPU), `perf120.fastfb_skip=1`, `perf120.mali_pa_flush=1`, `perf120.v26_smooth=1`.
  - **Benchmark-only knob `perf120.bench_opp=0|1`**: strictly `0` in normal operation; temporarily enabled during controlled runs and auto-restored by `run_violin_benchmark.py`, with fail-closed thermal cutoffs (`SoC >= 75 °C` or `batt >= 41.0 °C`).
  - Other tuning knobs: `fc.usb_opt=0/1`, `audio.hw`; never enable `usb.host=1` while debugging over USB CDC (switching to Host mode drops the CDC channel immediately).
- Safe reboot helpers: `reboot.bootloader` (Fastboot) and `reboot.android` (returns cleanly to untouched Android `slot a`).

## 3. Hardware & System Invariants

1. **GPU Page Tables & Mappings (`PRJ-068` / `PRJ-069`)**: LPAE entries must set `SH=3` (Inner Shareable); `IOConnectMapMemory64` must use `0x401u` (WriteCombine); `05-xring-o1-pmap-wc-and-sh-inner.patch` stacks `SH_INNER_MEMORY (0x3)` atomically with `pmap_wc_fix`.
2. **Quad-Woofer Speaker Protection**: `XringAudio` v1.6 enforces `active_play_mask=0x2B`, `AMP_HPF_PCM_EN=1`, `WD_MODE=0`, and non-union 2-bundle HAL overlay (`ViolinAudioPlugIn.driver` + `BTAudioHALPlugin.driver`).
3. **Backlight Regression Guard**: Dual `KTZ8866A@0x11` requires `XringBacklightFixCore.h` without touching `0x08` bias bits.
4. **Keep `locationd` & `airplayd` Disabled; Enable `bluetoothd`**: `violin_launchd_patch.py` keeps `locationd` (24A446 98% CPU PAC spin loop) and `airplayd` (24A446 watchdog timeout) disabled while un-disabling `bluetoothd`/`BlueTool` alongside `10-xring-o1-hvg-sysctl-bt.patch`.
5. **Exclude `wave3.0f` Track 2 Objects**: Experimental Track 2 VM/pager objects caused `Text page corruption` and spontaneous reboots on 24A446 and are permanently excluded; Cryptex dyld shared cache relies solely on verified `09-xring-o1-cryptex-vfs-shared-region.patch`.
6. **TrustZone MMIO Fences**: Never access `dwuart3@0xEC118000` or `UFS_SECURITY@0x0CC` (immediate external abort).
7. **Inactive `boot_b` Only**: Maintain a verified stock 96 MiB `boot_b` backup; never touch `boot_a`, `vendor_boot_a`, `xhee_a/b`, or GPT.
