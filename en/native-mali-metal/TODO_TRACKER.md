# `violin` (XRING O1) Open-Source Progress & Verification Tracker

> **Language**: [简体中文](../../native-mali-metal/TODO_TRACKER.md) | English

Following [CONTRIBUTING.md](../CONTRIBUTING.md) Section 4, this tracker records **progress status** separately from **per-scope verification results (build / unit tests / on-device)**.

## 1. Status & Verification Matrix

| Module / Task | Progress Status | Verification (Build / Unit Test / On-Device) | Evidence Type | Baseline & Notes |
| --- | --- | --- | --- | --- |
| `uefi-violin` 11.75 GiB + VNPDISK2 CRC-32 + Offline Charger | Published | Build: historical CLANGPDB pass; Unit test: pass (114/114 + 240 B AArch64 stack); On-device: historical `boot_b` pass, staged repo pending re-test | Build/Unit + historical on-device | `liang1228/uefi-violin@3d3c271134` |
| `UniXNU-xring-o1-common` Wave 2 Drivers (9 groups) + XNU Patches `03`/`04` | Published | Build: 0-fuzz patch dry-run pass; Unit test: pass (35/35 incl. 7 AArch64 freestanding); On-device: historical Wave 2 pass, staged repo pending pack re-test | Build/Unit + historical on-device | `liang1228/UniXNU-xring-o1-common@9fb8bdd7cf` |
| `NativeMaliMetal` Standalone Repo (Folded `v3.2`) | Published | Build: pass; Unit test: pass (7/7 Mesa Asserts-ON + ASan/UBSan + `libpandecode-arch-v13`, public & corpus modes, `forb_ldd=0`); On-device: historical Stage-9C/9D & Wave 2.5 `v3.2` pass, standalone pack pending re-test | Build/Unit + historical on-device | `liang1228/NativeMaliMetal@ad0d5848f7` |
| `UniXNU-violin` Format 2 Alignment & 14-Area `porting.toml` | Published | Build: DTS `6918 B` pass; Unit test: pass (`porting-record.py` 14/14 incl. `--base origin/main`, `./unixnu` iPadOS 27 / macOS 27 resolve, `plugin_schema`, `violin_launchd_patch`, `test_ipawatch_v2` 45/45); On-device: pending post-push re-test | Build/Unit | `liang1228/UniXNU-violin@177ab746bd`; strictly free of FairPlay/AppStore & OEM binaries |
| `UniXNU-violin` Listing on `unixnu.com/devices/` | Pending | Build: unverified; Unit test: local `porting-record.py` pass; On-device: N/A | Build/Unit | `unixnu` topic added & `Porting record` CI passed; awaiting scheduled `sync-devices.yml` run |
| `macOS 27.3 (26C5035r)` `NativeMaliMetal` & Live Boot | In progress | Build: Format 2 `os_overrides` resolve pass; Unit test: N/A; On-device: unverified | Design + config resolve | Align private SPIs with `native-metal/MACOS_METAL_BUNDLE_CONTRACT.md` |
| `PRJ-067` Extended Interactive Tear-Free & Reconnect Soak | In progress | Build: pass; Unit test: pass; On-device: partial (DPU double-buffer pass; extended touch soak pending) | Single-run on-device | See [README.md](README.md) Section 3 |

## 2. Next Priorities

1. Push `uefi-violin` → `UniXNU-xring-o1-common` → `NativeMaliMetal` → `UniXNU-violin` in dependency order, add the `unixnu` topic on `liang1228/UniXNU-violin`, and verify green `Porting record` CI.
2. Run an end-to-end clean-checkout 10-core QEMU + live `boot_b` regression from the published open-source trees and backfill on-device status before moving this `LLM-Docs` PR out of `Draft`.
3. Expand `NativeMaliMetal` private SPIs for `macOS 27.3` using `native-metal/MACOS_METAL_BUNDLE_CONTRACT.md` and pursue 120 Hz tail-latency convergence.
