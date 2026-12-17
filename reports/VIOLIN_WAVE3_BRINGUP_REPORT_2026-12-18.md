# 小米平板 7S Pro（`violin` / XRING O1）Wave 3.0a..3.0i 开源收口与验证报告（2026-12-18）

> **Language**: 简体中文 | [English](../en/reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md)

本报告记录 **Xiaomi Pad 7S Pro（`violin` / `O81A` / 玄戒 `XRING O1` / ARM Immortalis-G925 MC16）** 在 2026-12-18 完成的 `wave2.9l → wave3.0i` 阶段开源收口结果，并严格区分**本地整理仓构建/单测结果**与**历史实机 `boot_b` 验证基线**。

- **硬件目标**：Xiaomi Pad 7S Pro（10 核 `arm64e`：`2× Cortex-A520 + 6× Cortex-A725 + 2× Cortex-X925`；Immortalis-G925 MC16 `PAN_ARCH=13` / `GPU_ID=0xd8300015`；16 GiB LPDDR5X；3200×2136 @ 120 Hz）
- **OS 目标**：`iPadOS 27.0.1 (24A446)`，`xnu-12377.121.6` `RELEASE_ARM64_BCM2837` 32-kext `MH_FILESET`
- **相关总览**：[../README.md](../README.md) · [../native-mali-metal/README.md](../native-mali-metal/README.md) · [../native-mali-metal/TODO_TRACKER.md](../native-mali-metal/TODO_TRACKER.md) · [../platform/BOOT_ARGS_AND_INVARIANTS.md](../platform/BOOT_ARGS_AND_INVARIANTS.md)

---

## 1. 关联仓库基线与提交（`main` 分支，依赖序）

| 序号 | 仓库 | 本次状态 | 本地已验证提交 SHA |
| ---: | --- | --- | --- |
| 0 | `liang1228/uefi-violin` | 无改动（沿用 Wave 2 已推送基线） | `3d3c271134112473363ab51a3f62996f451a2383` |
| 1 | `liang1228/UniXNU-xring-o1-common` | Wave 3 驱动与 XNU 补丁 `05`..`10` 提交 | `e0a326f57aad388505d33d65205cf6815718e444` |
| 2 | `liang1228/NativeMaliMetal` | 折叠 `wave2.9q..3.0h` 源码提交 | `a353fdb9656be66bffd669381cb12099e7bcc1c0` |
| 3 | `liang1228/UniXNU-violin` | `feeds.toml`、用户态工具与 `porting.toml` 双步提交 | `7d5224d649f1add18b41a8dd5e268463e3717e48` |
| 4 | `liang1228/LLM-Docs` | 仅更新 `main` 双语文档（`docs/violin-mali-metal` 未动） | `main`（本批收口） |

---

## 2. Wave 3.0a..3.0i 关键里程碑（历史 `boot_b` 实机验证）

1. **硬件视频解码（`XringVcodec` v2.6 + `vt_d5500_probe`）**
   - 修复 Gate 0 媒体 SMMUv3 Q-channel 拆链，支持 H.264/HEVC 8-bit 与 10-bit B-Pyramid（`AppleD5500` 半虚拟化接口，实机默认 `vcodec.d5500=1`）。
   - `vt_d5500_probe` 实机通过：Direct IOKit `AppleD5500` ABI 冒烟测试 PASS、`13/13` HW 视频流（59/59 帧逐像素哈希精确匹配）、`--error-recover` 与 `--av1`（`av1_supported=0`，`decSpec=NULL`，`AV1SW + Metal` 64×64 NV12 校验 PASS）。
2. **蓝牙与 Wi-Fi 7 共存（`XringBt` v2.7a + `violin-bluetool` + `10-xring-o1-hvg-sysctl-bt.patch`）**
   - 打通 Skywalk `com.apple.uart.sk.bluetooth` / `H4BC:POSIX`、RGU 快速冷启动、`IODeviceTree` NUL 结尾 `OSData` 修复、Wi-Fi 7 硬件共存屏障，并在 `violin_launchd_patch.py` 中恢复 `bluetoothd`/`BlueTool`（同时保持 `locationd` 与 `airplayd` 禁用）。
   - 实机默认 `bt.enable=2` 稳定就绪 `READY(15)`，Wi-Fi 7 SSH 共存测试 `10/10` 通过。
3. **传感器与自动旋转（`XringSensors` v2.4 + `ViolinHidInput`）**
   - Stage 2 NuttX SensorHub PL320 IPC 上线（`sensors.shub=1`、`rot=3`），支持 360° 竖屏/横屏自动旋转与息屏 `0.0 Hz` 空闲降频暂停。
4. **Cryptex VFS 与 `bindfs` 共享缓存（`09-xring-o1-cryptex-vfs-shared-region.patch` + `violin-cryptex-probe`）**
   - 为 PID 2+ 进程清除 `kern.dyld_flags` bit 3 延迟解析、隐藏根分区 `Cryptex1,SystemOS` `MNT_UNION` 下的 `/usr/lib` 动态库，并允许只读非 union `bindfs` `/private/preboot/Cryptexes/OS/System` 映射 dyld shared cache。
   - 实机 `violin-cryptex-probe` **`10/10 PASS`**，`shared_region` 拒绝计数 `0`。
5. **性能、缓存一致性与 X925 调度（`XringPerf` `perf-120hz@2.7` + XNU 补丁 `05`..`08`）**
   - `05-xring-o1-pmap-wc-and-sh-inner.patch`：将 `SH_INNER_MEMORY (0x3)` 与 `pmap_wc_fix` 原子叠加于 `pmap` / `pmap_data` / `arm_vm_init` / `start`。
   - `06-xring-o1-bcm2837-perf.patch`：8 项可独立开关的 `arm64e` 优化（`ssbs`、`crypto`、64 位 `ccidx` 暴露 16 MiB DSU LLC、`idle_tlb=core`、`idle_pop`、`io_flush_skip`、以及 `backboardd`/`SpringBoard`/`WindowServer` 的 `ui_tg` `thread_group`）。
   - `07-xring-o1-sched-x925.patch`：`sched_clutch` `policy=3`（`violin_x925_1t=1`），将 `FIXPRI/FG/IN/DF` 优先路由至 Cortex-X925（`cpu8..9`），`UT/BG` 隔离至 `E` 核（`cpu0..3`），`sched_edge_config_verify=PASS`（`strict=0, trans=0, iso=0`）。
   - `08-xring-o1-subr-log-oslog-race.patch`：修复 `/dev/oslog` 多核竞态，消除 `logd` 自旋风暴。
   - `XringPerf` v2.7：PM v9.5 解锁 `9600 Mbps` LPDDR5X / `1594 MHz` L3 / `1200 MHz` GPU 及带硬件温控 Fail-Closed（`SoC >= 75 °C` / `batt >= 41.0 °C`）的 `perf120.bench_opp`；Mali KMD `v2.6b` 实现 MMU Fault 隔离恢复（`mali flt=0`）；Display ProbeV16（`dpu uf=0`）。
6. **`NativeMaliMetal`（`wave2.9q..3.0h`）与 `15/15` 像素回归门控**
   - 直接折叠 360° 竖屏 blit 旋转（`wave2.9q`）、P1-1..P1-4 流畅度、Defect A2 队列同步、M1/M2 闪烁消除与 `NmSmallBufSlab` 1 MiB WC 小缓冲 slab 子分配器（保持 `.nmvalhall` Format v7 / ABI v11）。
   - 实机 `/usr/libexec/violin_pixel_regression`：`--compare-golden` **`15/15 PASS`**（门限 `max_delta=2`，全部 15 项实测 `max_delta=0`，含 `13_carenderer_layers` `crc32=98222cdf`）。
   - 全流程 `wave3.0i` `boot_b` 实机崩溃增量：`0` mobile crashes、`0` system crashes、`0` panics/PAC/SError。

---

## 3. 整理仓离线门控验证结果（本地 `work/upstream-release-20261218/`）

| 仓库 / 门控项 | 验证内容与实测结果 | 状态 |
| --- | --- | --- |
| `UniXNU-xring-o1-common` | `patches/xnu/03..10` 顺序 `0` fuzz 干净打补丁；`scripts/run-host-tdd.sh` 11 个测试区全过（含 `VCodec` 21/21、`BT` 49/49、`Sensors` 19 组 / 16 自检、`Perf120` v2.3 7,099 / v2.4 82,394 / v2.5 104,254 / v2.6a 1,114 / v2.6b 102 / v2.7 38,712、`SH_INNER` 108/108、`XNU Perf` 249/249、`X925 Sched` 13,448/13,448、Cryptex VFS/SR 与 AArch64 freestanding 检查） | PASS |
| `NativeMaliMetal` | 全量 `.py` `py_compile` 通过；`tools/run_host_tdd.py` **`11/11 PASS`**（Mesa Asserts-ON `__assert_fail=True` + ASan/UBSan + `libpandecode-arch-v13` + `forb_ldd=0`） | PASS |
| `UniXNU-violin` | `porting-record.py check` 独立与 `--base origin/main` 均通过（14 区）；`dtc` 编译 `6918 B`；`package.sh` 与上游逐字节一致；隔离 `./unixnu` `defconfig/status/tree` 通过；`plugin_schema.py` 6/6、`run_violin_benchmark.py --selftest` 75/75、`test_perf_suite_core` 4306/4306、`test_ipawatch_v2` 45/45 | PASS |
| 卫生审计（`audit_release_hygiene.py`） | 只读基线零漂移；`feeds.toml` 40 位 SHA 与兄弟整理仓精确对齐；零二进制/超大文件/私有路径/设备序列号/局域网 IP/DRM/专有组件残留 | PASS |

---

## 4. `wave3.0h` vs `wave3.0i` vs `Android 17` 实机基准对照（历史 `boot_b` vs `slot a`）

冷机（`26.8–27.1 °C`，3 轮中位数）实机对比结果，使用仓库内置 `userspace/perf-suite`（Android 侧采用等价 NEON 算子与 Vulkan `1.3.278`）：

- **诚实 DVFS 与频率披露**：在 `bench-opp` 模式（`perf120.bench_opp=1`，测完自动归 `0`，`SoC >= 75 °C` 或 `batt >= 41.0 °C` 硬件熔断）下，PM v9.5 将 Cortex-X925 锁定在可持续非 Turbo 档位（实测 `cpu=1795/1891/3043/3398 MHz`、`l3=1594 MHz`、`gpu=1200 MHz`、`ddr=9600 Mbps`）；而原厂 `Android 17`（`slot a`，`6.18.21-android17-5`，`Mali-G925-Immortalis`）保留动态 Turbo DVFS，单核短时爆发可冲至更高 X925 Turbo 频率（约 3.7 GHz），因此 `1T` 内存带宽与单核缓存延迟指标存在频率档位差异。

| 指标 | 单位 | `w3h dynamic` | `w3i dynamic` | `w3i bench-opp` | `w3i/w3h opp` | `Android 17` | `w3i opp vs Android` |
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

## 5. 严格排除项与脱敏边界

- 严格排除实验性 `wave3.0f` Track 2 补丁对象（在 24A446 实机上曾导致 `Text page corruption` 与自发重启）。
- 严格排除任何 DRM/专有/AppStore 组件、原厂 Android 专有二进制或内核模块、私有构建路径、设备序列号、局域网 IP 及凭证。
- 所有用户态压测与基准工具（`userspace/perf-suite/run_violin_benchmark.py` 等）均已改为通过环境变量 / CLI 参数化，不含任何硬编码个人环境信息。
