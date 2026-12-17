# `violin` (XRING O1 / Xiaomi Pad 7S Pro) UniXNU LLM-Docs

> **Language**: [简体中文](../README.md) | English

This repository hosts the bilingual architecture notes, native Mali Metal V2 contracts, platform boot-args/invariants, verification snapshots, and contributor guidelines for **Xiaomi Pad 7S Pro (`violin` / `O81A` / Xiaomi `XRING O1` / ARM Immortalis-G925 MC16)** under UniXNU Format 2 (following [`UniXNU/LLM-Docs`](https://github.com/UniXNU/LLM-Docs) documentation standards).

> [!IMPORTANT]
> Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening GPU or kernel PRs: keep PRs in `Draft` until self-tested, separate progress status from per-scope verification (build / unit test / on-device), archive negative results, and enforce strict sanitization.
> For optional upstream PRs to `UniXNU/LLM-Docs`, the clean upstream-based branch [`docs/violin-mali-metal`](https://github.com/liang1228/LLM-Docs/tree/docs/violin-mali-metal) is preserved separately.

## Companion Repositories (`liang1228/*`)

| Repository | Role | Verified `main` Commit |
| --- | --- | --- |
| [`liang1228/UniXNU-violin`](https://github.com/liang1228/UniXNU-violin) | Format 2 board repo (`board.toml`, `feeds.toml`, `porting.toml`, DTS, Audio HAL, `perf-suite` & probes, `unixnu` topic) | `7d5224d649` |
| [`liang1228/UniXNU-xring-o1-common`](https://github.com/liang1228/UniXNU-xring-o1-common) | Shared XRING O1 SoC kernel drivers (incl. `XringVcodec` v2.6 / `XringBt` v2.7a / `XringSensors` v2.4 / `XringPerf` v2.7, 11 Host TDD sections) & XNU patches `01`..`10` | `e0a326f57a` |
| [`liang1228/NativeMaliMetal`](https://github.com/liang1228/NativeMaliMetal) | Standalone native Darwin `arm64e` Mali CSF v13 Metal V2 compiler & runtime (folded `wave2.9q..3.0h` 1 MiB WC slab, 11 Host TDD suites, zero runtime Vulkan dep) | `a353fdb965` |
| [`liang1228/uefi-violin`](https://github.com/liang1228/uefi-violin) | 11.75 GiB Bank 1 EDK II (`ViolinPkg`) firmware, VNPDISK2 IEEE CRC-32, XHEE Hyplog & offline charger guard | `3d3c271134` |
| [`liang1228/UniXNU-usb-mirror`](https://github.com/liang1228/UniXNU-usb-mirror) | USB-C live screen mirroring, serial telemetry & reverse input control (`modules/usb-mirror` submodule) | `main` |

## `native-mali-metal/` — Native `Metal → Immortalis-G925 (CSF v13)` Architecture & Tracker

- [native-mali-metal/README.md](native-mali-metal/README.md): XRING O1 / Immortalis-G925 MC16 (`PAN_ARCH=13`, `GPU_ID=0xd8300015`) baseline, `NativeMaliMetalV2.bundle` layered architecture, `.nmvalhall` v7/ABI 11 contract, Wave 3 optimizations, and confirmed negative results
- [native-mali-metal/TODO_TRACKER.md](native-mali-metal/TODO_TRACKER.md): Separated progress vs build/unit-test/on-device verification matrix and next `macOS 27.3` / 120 Hz priorities

## `platform/` — XRING O1 Boot-Args, Runtime Knobs & Hardware Invariants

- [platform/BOOT_ARGS_AND_INVARIANTS.md](platform/BOOT_ARGS_AND_INVARIANTS.md): Core & Wave 3 `boot-args`, USB CDC `diag.*`/`knob.*`, 38.4→24.0 MHz virtual timebase, quad-woofer protection, `PRJ-067`..`PRJ-070`, TrustZone fences, and `boot_b` safety rules

## `reports/` — Open-Source Staging & Verification Snapshots

- [reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md](reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md): 2026-12-18 Wave 3.0a..3.0i staging, `VCodec/BT/Sensors/Cryptex/X925/Metal` milestones, `15/15` pixel gate, and `wave3.0h/3.0i vs Android 17` live silicon benchmarks
- [reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md](reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md): 2026-12-12 Wave 2 4-repo open-source release, Format 2 checks, green `Porting record` CI, and historical on-device reference metrics
