# Xiaomi Pad 7S Pro (`violin` / XRING O1) Wave 3.0a..3.0i Open-Source Release Report (2026-12-18)

> **Language**: [简体中文](../../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md) | English

This report records the 2026-12-18 `wave2.9l → wave3.0i` open-source staging release for **Xiaomi Pad 7S Pro (`violin` / `O81A` / Xiaomi `XRING O1` / ARM Immortalis-G925 MC16)**, keeping **staged build/unit-test evidence** strictly separate from **historical live `boot_b` silicon verification**.

- **Hardware Target**: Xiaomi Pad 7S Pro (10-core `arm64e`: `2× Cortex-A520 + 6× Cortex-A725 + 2× Cortex-X925`; Immortalis-G925 MC16 `PAN_ARCH=13` / `GPU_ID=0xd8300015`; 16 GiB LPDDR5X; 3200×2136 @ 120 Hz)
- **OS Target**: `iPadOS 27.0.1 (24A446)`, `xnu-12377.121.6` `RELEASE_ARM64_BCM2837` 32-kext `MH_FILESET`
- **Related Docs**: [../README.md](../README.md) · [../native-mali-metal/README.md](../native-mali-metal/README.md) · [../native-mali-metal/TODO_TRACKER.md](../native-mali-metal/TODO_TRACKER.md) · [../platform/BOOT_ARGS_AND_INVARIANTS.md](../platform/BOOT_ARGS_AND_INVARIANTS.md)

---

## 1. Companion Repositories & Commits (`main` Branch, Dependency Order)

| Order | Repository | Release Scope | Locally Verified Commit SHA |
| ---: | --- | --- | --- |
| 0 | `liang1228/uefi-violin` | Unchanged (reuses published Wave 2 baseline) | `3d3c271134112473363ab51a3f62996f451a2383` |
| 1 | `liang1228/UniXNU-xring-o1-common` | Wave 3 drivers + XNU patches `05`..`10` | `e0a326f57aad388505d33d65205cf6815718e444` |
| 2 | `liang1228/NativeMaliMetal` | Folded `wave2.9q..3.0h` sources & tests | `a353fdb9656be66bffd669381cb12099e7bcc1c0` |
| 3 | `liang1228/UniXNU-violin` | `feeds.toml`, userspace tools & two-step `porting.toml` | `7d5224d649f1add18b41a8dd5e268463e3717e48` |
| 4 | `liang1228/LLM-Docs` | Bilingual `main` docs only (`docs/violin-mali-metal` untouched) | `main` (this staging batch) |

---

## 2. Wave 3.0a..3.0i Milestones (Historical `boot_b` Live Silicon)

1. **Hardware Video Decode (`XringVcodec` v2.6 + `vt_d5500_probe`)**
   - Fixed Gate 0 Media SMMUv3 Q-channel teardown; enabled H.264/HEVC 8-bit & 10-bit B-Pyramid via `AppleD5500` paravirt (`vcodec.d5500=1` default on real silicon).
   - Live `vt_d5500_probe` passed: Direct IOKit `AppleD5500` ABI smoke test, `13/13` HW streams (`59/59` frames bit-exact hash match), `--error-recover`, and `--av1` (`av1_supported=0`, `decSpec=NULL`, `AV1SW + Metal` 64×64 NV12).
2. **Bluetooth & Wi-Fi 7 Coexistence (`XringBt` v2.7a + `violin-bluetool` + `10-xring-o1-hvg-sysctl-bt.patch`)**
   - Brought up Skywalk `com.apple.uart.sk.bluetooth` / `H4BC:POSIX`, RGU fast cold-boot, NUL-terminated `IODeviceTree` `OSData` fix, Wi-Fi 7 coexistence barrier, and un-disabled `bluetoothd`/`BlueTool` in `violin_launchd_patch.py` (keeping `locationd` & `airplayd` disabled).
   - Live `bt.enable=2` reached `READY(15)` with `10/10` Wi-Fi 7 SSH coexistence passes.
3. **Sensors & Auto-Rotation (`XringSensors` v2.4 + `ViolinHidInput`)**
   - Enabled Stage 2 NuttX SensorHub PL320 IPC (`sensors.shub=1`, `rot=3`) with 360° portrait/landscape auto-rotation and screen-off `0.0 Hz` idle pause.
4. **Cryptex VFS & `bindfs` Shared Region (`09-xring-o1-cryptex-vfs-shared-region.patch` + `violin-cryptex-probe`)**
   - Clears `kern.dyld_flags` bit 3 for PID 2+ resolution, hides root `Cryptex1,SystemOS` `MNT_UNION` `/usr/lib` dylibs, and permits read-only non-union `bindfs` `/private/preboot/Cryptexes/OS/System` dyld shared cache mapping.
   - Live `violin-cryptex-probe` passed **`10/10`** with `0` `shared_region` rejections.
5. **Performance, Coherency & X925 Scheduling (`XringPerf` `perf-120hz@2.7` + XNU Patches `05`..`08`)**
   - `05-xring-o1-pmap-wc-and-sh-inner.patch`: stacks `SH_INNER_MEMORY (0x3)` atomically with `pmap_wc_fix` across `pmap`, `pmap_data`, `arm_vm_init`, and `start`.
   - `06-xring-o1-bcm2837-perf.patch`: 8 switchable `arm64e` optimizations (`ssbs`, `crypto`, 64-bit `ccidx` exposing 16 MiB DSU LLC, `idle_tlb=core`, `idle_pop`, `io_flush_skip`, `ui_tg` `thread_group` for `backboardd`/`SpringBoard`/`WindowServer`).
   - `07-xring-o1-sched-x925.patch`: `sched_clutch` `policy=3` (`violin_x925_1t=1`) routing `FIXPRI/FG/IN/DF` to Cortex-X925 (`cpu8..9`) with `UT/BG` isolated to `E` (`cpu0..3`), `sched_edge_config_verify=PASS` (`strict=0, trans=0, iso=0`).
   - `08-xring-o1-subr-log-oslog-race.patch`: fixes `/dev/oslog` SMP race eliminating `logd` spin storms.
   - `XringPerf` v2.7: PM v9.5 unlocking `9600 Mbps` LPDDR5X / `1594 MHz` L3 / `1200 MHz` GPU + thermal fail-closed `perf120.bench_opp` (`SoC >= 75 °C` / `batt >= 41.0 °C`); Mali KMD `v2.6b` fault recovery (`mali flt=0`); Display ProbeV16 (`dpu uf=0`).
6. **`NativeMaliMetal` (`wave2.9q..3.0h`) & `15/15` Pixel Regression Gate**
   - Folded 360° portrait blit rotation (`wave2.9q`), P1-1..P1-4 smoothness, Defect A2 queue sync, M1/M2 flicker cure, and `NmSmallBufSlab` 1 MiB WC small-buffer slab suballocator (preserving `.nmvalhall` Format v7 / ABI v11).
   - Live `/usr/libexec/violin_pixel_regression --compare-golden`: **`15/15 PASS`** (`max_delta_threshold=2`, observed `max_delta=0` across all 15 tests including `13_carenderer_layers` `crc32=98222cdf`).
   - Full `wave3.0i` `boot_b` CrashReporter delta: `0` mobile crashes, `0` system crashes, `0` panics/PAC/SError.

---

## 3. Staged Tree Offline Gate Results (`work/upstream-release-20261218/`)

| Repository / Gate | Checks Executed & Observed Output | Status |
| --- | --- | --- |
| `UniXNU-xring-o1-common` | Clean 0-fuzz apply of `patches/xnu/03..10`; all 11 sections of `scripts/run-host-tdd.sh` passed (`VCodec` 21/21, `BT` 49/49, `Sensors` 19 groups / 16 selftests, `Perf120` v2.3 7,099 / v2.4 82,394 / v2.5 104,254 / v2.6a 1,114 / v2.6b 102 / v2.7 38,712, `SH_INNER` 108/108, `XNU Perf` 249/249, `X925 Sched` 13,448/13,448, Cryptex VFS/SR, AArch64 freestanding) | PASS |
| `NativeMaliMetal` | `py_compile` across all `.py` files passed; `tools/run_host_tdd.py` **`11/11 PASS`** (Mesa `__assert_fail=True` + ASan/UBSan + `libpandecode-arch-v13` + `forb_ldd=0`) | PASS |
| `UniXNU-violin` | `porting-record.py check` standalone & `--base origin/main` passed (14 areas); `dtc` compiled `6918 B`; `package.sh` byte-identical; isolated `./unixnu` `defconfig/status/tree` passed; `plugin_schema.py` 6/6, `run_violin_benchmark.py --selftest` 75/75, `test_perf_suite_core` 4306/4306, `test_ipawatch_v2` 45/45 | PASS |
| Hygiene (`audit_release_hygiene.py`) | Read-only baseline unchanged; `feeds.toml` 40-char SHAs match sibling staged repos; 0 forbidden binaries, oversized files, personal paths, serials, LAN IPs, or DRM/proprietary tokens | PASS |

---

## 4. Live Silicon 3-Way Benchmarks (`wave3.0h` vs `wave3.0i` vs `Android 17`)

Measured cold (`26.8–27.1 °C`, 3-run median) using `userspace/perf-suite` (`android_cpu_mem_bw` / `android_gpu_microbench` matched NEON + Vulkan `1.3.278` on stock `slot a`):

- **Honest DVFS / Frequency Disclosure**: In `bench-opp` mode (`perf120.bench_opp=1`, auto-restored to `0` post-run, hardware fail-closed at `SoC >= 75 °C` or `batt >= 41.0 °C`), PM v9.5 locks Cortex-X925 to its sustainable non-turbo OPP (`cpu=1795/1891/3043/3398 MHz`, `l3=1594 MHz`, `gpu=1200 MHz`, `ddr=9600 Mbps`). Stock `Android 17` (`slot a`, `6.18.21-android17-5`, `Mali-G925-Immortalis`) retains dynamic turbo DVFS (~3.7 GHz on short 1T bursts), which accounts for part of the single-thread cache latency and 1T memory bandwidth gap.

| Metric | Unit | `w3h dynamic` | `w3i dynamic` | `w3i bench-opp` | `w3i/w3h opp` | `Android 17` | `w3i opp vs Android` |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| `BENCH_MEM_READ_64K_1T` | GB/s | 11.09 | 11.09 | 16.22 | 0.0% | 79.59 | -79.6% |
| `BENCH_MEM_WRITE_64K_1T` | GB/s | 6.62 | 28.96 | 9.68 | +0.1% | 100.74 | -90.4% |
| `BENCH_MEM_COPY_1M_1T` | GB/s | 26.24 | 24.70 | **41.20** | +169.1% | 100.84 | -59.1% |
| `BENCH_MEM_COPY_8M_1T` | GB/s | 25.95 | 25.91 | **40.76** | +182.7% | 73.66 | -44.7% |
| `BENCH_MEM_READ_64M_1T` | GB/s | 17.56 | 17.91 | **28.73** | +78.3% | 41.26 | -30.4% |
| `BENCH_MEM_WRITE_64M_1T` | GB/s | 19.50 | 19.10 | **22.95** | +146.0% | 50.48 | -54.5% |
| `BENCH_MEM_COPY_64M_1T` | GB/s | 25.61 | 25.37 | **39.88** | +176.2% | 42.83 | -6.9% |
| `BENCH_MEM_READ_64M_10T` | GB/s | 41.96 | 35.92 | **78.68** | +5.4% | 50.08 | **+57.1%** |
| `BENCH_MEM_COPY_64M_10T` | GB/s | 50.69 | 50.12 | **55.60** | -3.9% | 50.70 | **+9.7%** |
| `BENCH_MEM_TRIAD_64M_10T` | GB/s | 44.38 | 43.73 | **49.58** | +6.1% | 46.25 | **+7.2%** |
| `BENCH_LAT_L1_16K` | ns | 3.34 | 3.34 | **2.12** | +24.0% | 1.20 | -76.7% |
| `BENCH_LAT_L2_512K` | ns | 10.98 | 10.98 | **6.97** | +17.4% | 2.01 | -246.8% |
| `BENCH_LAT_L3_4M` | ns | 15.04 | 14.53 | **9.37** | -2.0% | 4.84 | -93.6% |
| `BENCH_LAT_DRAM_64M` | ns | 152.79 | 149.30 | 122.11 | -26.1% | 59.74 | -104.4% |
| `BENCH_SSBS_HISTOGRAM` | MB/s | 161.46 | **983.12** | **1553.43** | +0.1% | 2949.57 | -47.3% |
| `BENCH_SSBS_ZLIB_CHAIN` | MB/s | 43.17 | **196.60** | **309.40** | -0.0% | 695.02 | -55.5% |
| `BENCH_CRYPTO_AES256_CTR` | MB/s | 2066.44 | 2067.31 | **3261.35** | -0.0% | 4196.49 | -22.3% |
| `BENCH_CRYPTO_SHA256` | MB/s | 912.03 | 912.13 | **1437.87** | -0.0% | 1665.34 | -13.7% |
| `BENCH_ALU_FP32_FMA` | GFLOPS | 2364.21 | 2369.68 | **2384.57** | +0.1% | 1353.01 | **+76.2%** |
| `BENCH_ALU_FP16_FMA` | GFLOPS | 4490.14 | 4472.42 | **4528.80** | -0.4% | 2632.70 | **+72.0%** |
| `BENCH_SGEMM_1024` | GFLOPS | 172.45 | 172.64 | **172.69** | +0.0% | 115.79 | **+49.1%** |
| `BENCH_BLUR_3K_6PASS` | ms (FPS) | 3.34 (299.51) | 3.34 (299.66) | **3.08 (324.76)** | 0.0% | 3.89 (257.34) | **+20.8% (+26.2%)** |
| `BENCH_DISPATCH_SUBMIT` | us/submit | 147.05 | 159.47 | **100.59** | -2.4% | 140.75 | **+28.5%** |
| `BENCH_PIXEL_REGRESSION` | pass | 14/15 | **15/15** | **15/15 (`max_delta=0`)** | — | N/A | — |

---

## 5. Exclusions & Sanitization Boundaries

- Strictly excludes experimental `wave3.0f` Track 2 patch objects (which caused `Text page corruption` and spontaneous reboots on 24A446 live silicon).
- Strictly excludes DRM/proprietary/AppStore components, proprietary Android/Apple/OEM binaries or kernel modules, private host paths, device serial numbers, LAN IP addresses, and credentials.
- All benchmark and probe harnesses (`userspace/perf-suite/run_violin_benchmark.py`, etc.) accept environment variables / CLI arguments with zero hardcoded personal configuration.
