# `violin`（XRING O1）开源化进度与验证跟踪表

> **Language**: 简体中文 | [English](../en/native-mali-metal/TODO_TRACKER.md)

本表按 [CONTRIBUTING.md](../CONTRIBUTING.md) 第 4 节要求，将**进度状态**与**分项验证结果（构建 / 单测 / 实机）**严格分离记录。

## 1. 阶段进度与验证矩阵

| 模块 / 任务 | 进度状态 | 验证结果（构建 / 单测 / 实机） | 证据类型 | 适用基线与备注 |
| --- | --- | --- | --- | --- |
| `uefi-violin` 11.75 GiB + VNPDISK2 CRC-32 + 离线充电 | 已推送 | 构建：历史 CLANGPDB 通过；单测：通过（114/114 + AArch64 栈深 240 B）；实机：历史 `boot_b` 通过，Wave 3 无改动 | 构建/单测 + 历史单轮实机 | `liang1228/uefi-violin@3d3c271134` |
| `UniXNU-xring-o1-common` Wave 3 驱动（`VCodec` v2.6、`BT` v2.7a、`Sensors` v2.4、`Perf` v2.7）+ XNU 补丁 `01`..`10` | 本地已验证提交 | 构建：补丁 `03..10` 零 fuzz 干跑通过；单测：通过（`run-host-tdd.sh` 11 大项全过，含 VCodec 21/21、BT 49/49、Sensors 19 组 / 16 自检、SH_INNER 108/108、XNU Perf 249/249、X925 调度 13,448/13,448）；实机：历史 Wave 3.0i `boot_b` 通过，整理仓待整包复测 | 构建/单测 + 历史 Wave 3.0i 实机 | `liang1228/UniXNU-xring-o1-common@e0a326f57a` |
| `NativeMaliMetal` 独立仓（Wave 2.9q..3.0h 竖屏/流畅度/1 MiB WC slab） | 本地已验证提交 | 构建：通过；单测：通过（`11/11` Mesa Asserts-ON + ASan/UBSan + `libpandecode-arch-v13`，`forb_ldd=0`）；实机：历史 Wave 3.0i `boot_b` 像素门控 `15/15 PASS (max_delta=0)`，整理仓待复测 | 构建/单测 + 历史 Wave 3.0i 实机 | `liang1228/NativeMaliMetal@a353fdb965` |
| `UniXNU-violin` Format 2 合规收口、`perf-suite` 与 14 区 `porting.toml` | 本地已验证提交 | 构建：DTS `6918 B` 编译通过、`package.sh` 逐字节一致；单测：通过（`porting-record.py` 14/14 含 `--base origin/main`、`plugin_schema` 6/6、`run_violin_benchmark.py` 75/75、`test_perf_suite_core` 4306/4306、`test_ipawatch_v2` 45/45）；实机：历史 Wave 3.0i `boot_b` 通过，整理仓待推送后复测 | 构建/单测 + 历史 Wave 3.0i 实机 | `liang1228/UniXNU-violin@7d5224d649`，已彻底排除 `wave3.0f` Track 2、DRM/专有组件与私有固件 |
| `UniXNU-violin` 上榜 `unixnu.com/zh/devices/` | 待处理 | 构建：未验证；单测：本地 `porting-record.py` 14/14 通过；实机：不适用 | 构建/单测 | 已添加 `unixnu` topic，Wave 3 推送后待 `Porting record` CI 与 `sync-devices.yml` 同步 |
| `macOS 27.3 (26C5035r)` `NativeMaliMetal` 扩展与实机启动 | 进行中 | 构建：Format 2 `os_overrides` 解析通过；单测：不适用；实机：未验证 | 设计推断 + 配置解析 | 参考 `native-metal/MACOS_METAL_BUNDLE_CONTRACT.md` 补齐 macOS 私有 SPI |
| `PRJ-067` 长时交互无撕裂与重连回归 | 部分收口 | 构建：通过；单测：通过（`11/11`）；实机：Wave 3.0c/3.0h 修复 M1/M2 闪屏与 Defect A2 竞态，`15/15` 像素回归通过；长时触控浸泡持续观察中 | 历史实机回归 | 详见 [README.md](README.md) 第 3 节与 [../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md](../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md) |

## 2. 下一步优先项

1. 按依赖顺序推送 `UniXNU-xring-o1-common` → `NativeMaliMetal` → `UniXNU-violin` → `LLM-Docs`（`uefi-violin` 无改动保持 `3d3c271134`），并确认 `UniXNU-violin` `Porting record` CI 工作流全绿。
2. 从公开整理仓干净检出完成一轮端到端 10 核 QEMU 与实机 `boot_b` 回归，回填整理仓复测状态。
3. 对标 `native-metal/MACOS_METAL_BUNDLE_CONTRACT.md` 与 `native-metal/SHENG_120FPS_ROADMAP.md`，推进 `NativeMaliMetal` 的 macOS 27.3 SPI 覆盖、动态 X925 turbo DVFS 策略与 120 Hz 尾延迟收敛。
