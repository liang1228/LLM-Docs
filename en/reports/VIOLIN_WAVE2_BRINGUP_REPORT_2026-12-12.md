# `violin` Wave 2 Open-Source Staging & Verification Snapshot (2026-12-12)

> **Language**: [简体中文](../../reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md) | English

This snapshot captures the 4-repository Format 2 open-source staging results, automated host gate data, and historical on-device reference metrics for `violin` (Xiaomi Pad 7S Pro / O81A / XRING O1 / Immortalis-G925 MC16, `iPadOS 27.0.1 24A446`) as of `2026-12-12`.

## 1. Repository Baseline & Automated Verification Summary

| Repository | Commit SHA | Host TDD / Official Validator Results | Hygiene Audit |
| --- | --- | --- | --- |
| `liang1228/uefi-violin` | `3d3c271134112473363ab51a3f62996f451a2383` | `ViolinChargerCore` 114/114 (GCC ASan+UBSan / Clang UBSan-trap / G++ C++17), AArch64 freestanding 0 undefs, max stack `240 B` | 0 issues |
| `liang1228/UniXNU-xring-o1-common` | `9fb8bdd7cfe299d5a22e6126dcf82cacd4525fe0` | 35/35 Host TDD PASS (incl. `test_audio_v16` 215/215, `test_perf120` 7,099 checks, 8 Wi-Fi/PCIe suites, BT 14/14, VCodec 10/10, FastCharge v2.2 & 7 AArch64 freestanding), 2 new XNU patches 0-fuzz dry-run PASS | 0 issues |
| `liang1228/NativeMaliMetal` | `ad0d5848f782250ebacef237d307bdb4a46cbe42` | 7/7 suites PASS in both public (corpus-free) and 24A446 corpus modes (`has_assert_fail=True`, `forbidden_ldd=0`, clean `libpandecode-arch-v13`) | 0 issues |
| `liang1228/UniXNU-violin` | `177ab746bd5a514edd3bf613ae658d896841c425` | `scripts/package.sh` byte-identical to upstream template, `porting-record.py check` standalone & `--base origin/main` 14/14 PASS, `dtc` `6918 B` DTB, `./unixnu` resolves `ipados-27.0.1-24A446` (83 patches) & `macos-27.3-26C5035r`, `plugin_schema` / `violin_launchd_patch` / `test_ipawatch_v2` 45/45 PASS | 0 issues |

## 2. Historical On-Device Reference Metrics (`boot_b`)

- **Stage-9C / 9D Hardware Metal Bring-up**: Stage-9C 24/24 PASS, Stage-9D 26/26 PASS, 8-worker soak logged `7,820` hardware submits with `0` GPU MMU faults, DPU double-buffer `rdma_err=0`, and `8.55–12.80 ms` 90-frame presentation.
- **Wave 2.5 `NativeMaliMetal` v3.2 Universal Optimizations**: OOM-aware IOSurface idle BO LRU expanded to `128 entries / 192 MiB`, YCbCr idle cache to `192 MiB`, large-BO recycle pool to `6 slots / 96 MiB`, and bit-exact dual-row 4:2:0 NEON chroma-reuse kernel.
- **Wave 2.7 Virtual 24 MHz Timebase & Audio v1.6**: Division-free `38.4 → 24.0 MHz (×5/8)` scaling plus RT minimum quantum promotion resolved CoreAudio stutter and `KERN_INVALID_ARGUMENT`, paired with `XringAudio` v1.6 woofer protection and 2-bundle HAL overlay.
- **Open-Source Compliance Scope**: The four public repositories contain only open-source hardware drivers, the native Metal graphics stack, Audio HAL, and diagnostic tools, excluding any proprietary DRM/store patching code and all OEM/Apple binaries; the 5 required OEM firmware blobs are documented by provenance, byte size, and SHA-256 only in `UniXNU-violin/proprietary-files.txt`.

## 3. Remote Publication & CI Verification

- All 4 code repositories are published under `https://github.com/liang1228/*`, and `liang1228/UniXNU-violin` carries the `unixnu` GitHub topic.
- Upstream `UniXNU/UniXNU/.github/workflows/porting-record.yml@main` (`Device documentation`) completed with `success` on the published commit (https://github.com/liang1228/UniXNU-violin/actions/runs/48982854050).
