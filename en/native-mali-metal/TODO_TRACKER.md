# `violin` (XRING O1) Open-Source Progress & Verification Tracker

> **Language**: [简体中文](../../native-mali-metal/TODO_TRACKER.md) | English

Following [CONTRIBUTING.md](../CONTRIBUTING.md) Section 4, this tracker records **progress status** separately from **per-scope verification results (build / unit tests / on-device)**.

## 1. Status & Verification Matrix

| Module / Task | Progress Status | Verification (Build / Unit Test / On-Device) | Evidence Type | Baseline & Notes |
| --- | --- | --- | --- | --- |
| `uefi-violin` 11.75 GiB + VNPDISK2 CRC-32 + Offline Charger | Published | Build: historical CLANGPDB pass; Unit test: pass (114/114 + 240 B AArch64 stack); On-device: historical `boot_b` pass, unchanged in Wave 3 | Build/Unit + historical on-device | `liang1228/uefi-violin@3d3c271134` |
| `UniXNU-xring-o1-common` Wave 3 Drivers (`VCodec` v2.6, `BT` v2.7a, `Sensors` v2.4, `Perf` v2.7) + XNU Patches `01`..`10` | Locally verified & committed | Build: 0-fuzz patch dry-run (`03..10`) pass; Unit test: pass (all 11 `run-host-tdd.sh` sections incl. VCodec 21/21, BT 49/49, Sensors 19 groups/16 selftests, SH_INNER 108/108, XNU Perf 249/249, X925 Sched 13,448/13,448); On-device: historical Wave 3.0i `boot_b` pass, staged repo pending clean-checkout re-test | Build/Unit + historical Wave 3.0i on-device | `liang1228/UniXNU-xring-o1-common@e0a326f57a` |
| `NativeMaliMetal` Standalone Repo (Wave 2.9q..3.0h Portrait/Smoothness/1 MiB WC Slab) | Locally verified & committed | Build: pass; Unit test: pass (`11/11` Mesa Asserts-ON + ASan/UBSan + `libpandecode-arch-v13`, `forb_ldd=0`); On-device: historical Wave 3.0i `boot_b` pixel gate `15/15 PASS (max_delta=0)`, staged repo pending re-test | Build/Unit + historical Wave 3.0i on-device | `liang1228/NativeMaliMetal@a353fdb965` |
| `UniXNU-violin` Format 2 Alignment, `perf-suite` & 14-Area `porting.toml` | Locally verified & committed | Build: DTS `6918 B` pass, byte-identical `package.sh`; Unit test: pass (`porting-record.py` 14/14 incl. `--base origin/main`, `plugin_schema` 6/6, `run_violin_benchmark.py` 75/75, `test_perf_suite_core` 4306/4306, `test_ipawatch_v2` 45/45); On-device: historical Wave 3.0i `boot_b` pass, staged repo pending post-push re-test | Build/Unit + historical Wave 3.0i on-device | `liang1228/UniXNU-violin@7d5224d649`; excludes `wave3.0f` Track 2, DRM/proprietary & OEM binaries |
| `UniXNU-violin` Listing on `unixnu.com/devices/` | Pending | Build: unverified; Unit test: local `porting-record.py` 14/14 pass; On-device: N/A | Build/Unit | `unixnu` topic set; awaiting Wave 3 push `Porting record` CI & `sync-devices.yml` sync |
| `macOS 27.3 (26C5035r)` `NativeMaliMetal` & Live Boot | In progress | Build: Format 2 `os_overrides` resolve pass; Unit test: N/A; On-device: unverified | Design + config resolve | Align private SPIs with `native-metal/MACOS_METAL_BUNDLE_CONTRACT.md` |
| `PRJ-067` Extended Interactive Tear-Free & Reconnect Soak | Partially addressed | Build: pass; Unit test: pass (`11/11`); On-device: Wave 3.0c/3.0h resolved M1/M2 flicker & Defect A2 race, `15/15` pixel gate pass; long touch soak ongoing | Historical on-device regression | See [README.md](README.md) Section 3 & [../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md](../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md) |

## 2. Next Priorities

1. Push `UniXNU-xring-o1-common` → `NativeMaliMetal` → `UniXNU-violin` → `LLM-Docs` in dependency order (`uefi-violin` remains unchanged at `3d3c271134`) and verify green `Porting record` CI.
2. Run an end-to-end clean-checkout 10-core QEMU + live `boot_b` regression from the published open-source trees and backfill clean-checkout on-device results.
3. Expand `NativeMaliMetal` private SPIs for `macOS 27.3`, tune dynamic X925 turbo DVFS policies, and continue 120 Hz tail-latency convergence.
