# `violin` (XRING O1 / Immortalis-G925 MC16) Native Mali Metal & Display Architecture

> **Language**: [简体中文](../../native-mali-metal/README.md) | English

This document records the native Metal graphics stack (`NativeMaliMetalV2.bundle`), `XringMaliCsf` kernel driver, 120 Hz display/audio/power contracts, and confirmed negative results for Xiaomi Pad 7S Pro (`violin` / `O81A` / Xiaomi `XRING O1`, ARM **Immortalis-G925 MC16**, `PAN_ARCH=13`, `GPU_ID=0xd8300015`, `3200×2136 @ 120 Hz`, `iPadOS 27.0.1 24A446` `arm64e`).

See [TODO_TRACKER.md](TODO_TRACKER.md) for separated progress/verification tracking, [../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md](../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md) for the Wave 3 verification snapshot, and [../reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md](../reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md) for the earlier Wave 2 baseline.

## 1. Hardware Contract & Measured Baseline

| Item | Verified Specification |
| --- | --- |
| Device & OS | Xiaomi Pad 7S Pro (`violin` / `O81A`), `iPadOS 27.0.1 (24A446)`, `xnu-12377.121.6` `RELEASE_ARM64_BCM2837` 32-kext `MH_FILESET` |
| CPU & Timer | 10-core `arm64e` (`2× Cortex-A520 + 6× Cortex-A725 + 2× Cortex-X925`), GIC-700 (`0xEBC00000`/`0xEBC80000`), hardware `CNTFRQ_EL0 = 38.4 MHz` (division-free `×5/8` virtual scaling to `24.0 MHz`) |
| Memory Window | 16 GiB LPDDR5X; contiguous `11.75 GiB` Bank 1 UEFI window (`PcdSystemMemorySize = 0x2F0000000`), `8 GiB` XNU `owned_memory_size` (`0x200000000`), `kern.maxvnodes = 32768` |
| GPU Hardware | ARM Immortalis-G925 MC16 (Mali Valhall / CSF `PAN_ARCH=13`, `GPU_ID = 0xd8300015`, MMIO `0xE9F80000`); kernel transport `XringMaliCsf` v2 + `AGXAccelerator` |
| Display Scanout | `3200×2136 @ 120 Hz`, DPU RCH9 linear scanout (`BGRX8888`, `stride = 12800 B`) + dual `KTZ8866A@0x11` backlight + double-buffered hardware flip |
| Pipeline Cache | `.nmvalhall` persistent cache (`format_version = 7`, `abi_version = 11`) |
| Runtime Boundary | Zero runtime Vulkan loader, PanVK, `metal2vulkan-runtime`, or `libLLVM` shared-library dependencies; Mesa NIR/Valhall compiler archives linked statically at build time |

## 2. Layered Architecture & Multi-Repository Ownership

```text
iPadOS 27.0.1 (arm64e) Userspace
  └─ liang1228/NativeMaliMetal (NativeMaliMetalV2.bundle)
       ├─ objc/NativeMaliMetalV2/   ObjC++ Metal frontend (128-entry / 192 MiB OOM-aware IOSurface LRU, P1 smoothness & M1/M2 de-flicker)
       ├─ runtime/                  Command planner, large-BO pool (6×96 MiB), 1 MiB WC small-buffer slab, Defect A2 queue sync, dual-row NEON YCbCr
       ├─ cache/                    .nmvalhall pipeline cache (v7 / ABI 11)
       ├─ csf-mali/                 Mali CSF v13 command stream emitter (audited with libpandecode-arch-v13, 11/11 Host TDD)
       └─ compiler/ + air-to-nir/   Apple AIR / .metallib -> NIR -> Mali Valhall v13 (incl. 360° portrait blit rotation)
                 │
                 ▼ (XringMaliCsf wire ABI / IOConnectMapMemory64 0x401u WC + SH_INNER_MEMORY)
XNU arm64e Kernel
  ├─ liang1228/UniXNU-xring-o1-common  XringMaliCsf v2.6b, XringUfs, XringAudio v1.6, XringWifi/Bt v2.7a/Sensors v2.4/VCodec v2.6/Perf v2.7 + XNU patches 01..10
  └─ liang1228/UniXNU-violin           Format 2 board.toml / feeds.toml / dts / porting.toml / Audio HAL / perf-suite & diagnostics
                 │
                 ▼ (11.75 GiB Bank 1 + VNPDISK2 IEEE CRC-32 + XHEE Hyplog)
UEFI Firmware
  └─ liang1228/uefi-violin             ViolinPkg (Mu_Basecore CLANGPDB) + offline charger guard
```

## 3. Core Engineering Contracts & Confirmed Negative Results

| ID / Topic | Root Cause & Observation | Confirmed Invariant / Boundary |
| --- | --- | --- |
| `PRJ-068` LPAE Shareability | Omitting `SH=3` (Inner Shareable) on Mali CSF page tables causes stale GPU reads and MMU faults | Enforce `SH=3` on all LPAE entries; verified 7,820 live submits with `0` MMU faults |
| `PRJ-069` XNU Mapping Attrs | Missing `0x401u` WriteCombine on `IOConnectMapMemory64` breaks CSF ring coherency | All shared user/GPU queues map with `0x401u` WC |
| `PRJ-070` Mesa `bifrost_nir.c` | Valhall v13 shader compilation assert/OOB bug on complex desktop shaders | Fixed in compiler pipeline; all 7 host TDD suites require Mesa `__assert_fail` + ASan/UBSan + `libpandecode-arch-v13` |
| `PRJ-067` `backboardd` & Tearing | Unserialized blank swaps and async-disable flag mismatches caused `push_surface` aborts or tearing | Route blank and rendered swaps through the same DPU flip/completion queue; extended interactive soak remains an active regression item |
| `38.4 → 24.0 MHz` Virtual Timebase | XRING O1 timer runs at `38.4 MHz`, while 24A446 CoreAudio assumes `24 MHz` and requests 1200-tick RT quantums | Both `03-xring-o1-thread-policy-rt-fix.patch` and `04-xring-o1-timebase-24mhz.patch` (`×5/8`, `timebase-hz=0` rollback) are required |
| `com.apple.locationd` PAC Loop | On 24A446, `locationd` hits repeated `EXC_ARM_PAC_FAIL` then spins at 98% CPU, stalling daemons | Keep `com.apple.locationd` disabled; IMU rotation uses `ViolinHidInput` directly |
| Quad-Woofer & 2-Bundle HAL | Enabling unchecked channels or stock Apple HAL plug-ins risks speaker overdrive or routing conflicts | `XringAudio` v1.6 enforces `active_play_mask=0x2B`, `AMP_HPF_PCM_EN=1`, `WD_MODE=0`, and non-union 2-bundle HAL overlay |
| TrustZone MMIO Fences | Touching physical `dwuart3@0xEC118000` or `UFS_SECURITY@0x0CC` triggers `ESR=0x96000010` external abort | Keep physical UART3 disabled (use dual-ring `ramoops` + USB CDC); never touch `0x0CC` |
| Flashing Safety Boundary | `EDK2-XRING` removes `fastboot boot` | Flash inactive `boot_b` only with verified stock `boot_b` backup; never touch `boot_a`, `vendor_boot_a`, `xhee_a/b`, or GPT |

## 4. Companion Open-Source Repositories (Wave 3.0a..3.0i Locally Verified Commits)

| Org / Repo | Status | Locally Verified Commit SHA |
| --- | --- | --- |
| `liang1228/uefi-violin` | Published on `main` (unchanged in Wave 3) | `3d3c271134112473363ab51a3f62996f451a2383` |
| `liang1228/UniXNU-xring-o1-common` | Locally verified & committed on `main` (Wave 3.0i) | `e0a326f57aad388505d33d65205cf6815718e444` |
| `liang1228/NativeMaliMetal` | Locally verified & committed on `main` (Wave 3.0h) | `a353fdb9656be66bffd669381cb12099e7bcc1c0` |
| `liang1228/UniXNU-violin` | Locally verified & committed on `main` (`Porting record` 14/14 pass) | `7d5224d649f1add18b41a8dd5e268463e3717e48` |
