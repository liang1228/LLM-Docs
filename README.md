# `violin`（XRING O1 / 小米平板 7S Pro）UniXNU LLM-Docs

> **Language**: 简体中文 | [English](en/README.md)

本仓库存放 **小米平板 7S Pro（`violin` / `O81A` / 玄戒 `XRING O1` / ARM Immortalis-G925 MC16）** 的 UniXNU Format 2 图形栈、原生 Mali Metal V2、平台红线、启动参数参考、阶段验收报告与协作规范（沿用 [`UniXNU/LLM-Docs`](https://github.com/UniXNU/LLM-Docs) 双语与证据分级标准）。

> [!IMPORTANT]
> 提交图形或内核驱动 PR 前请先阅读 [CONTRIBUTING.md](CONTRIBUTING.md)：未经 Agent 或人类开发者实际自测通过前保持 `Draft`、状态与分项验证（构建 / 单测 / 实机）分离记录、强制归档负结果与严格脱敏。
> 如需向官方 `UniXNU/LLM-Docs` 提交上游 PR，本仓库已保留基于上游 `main` 的独立分支 [`docs/violin-mali-metal`](https://github.com/liang1228/LLM-Docs/tree/docs/violin-mali-metal)。

## 关联仓库总览（`liang1228/*`）

| 仓库 | 职责 | 当前已验证 `main` 提交 |
| --- | --- | --- |
| [`liang1228/UniXNU-violin`](https://github.com/liang1228/UniXNU-violin) | Format 2 主设备仓（`board.toml`、`feeds.toml`、`porting.toml`、DTS、Audio HAL、`perf-suite` 等用户态工具，`unixnu` topic） | `7d5224d649` |
| [`liang1228/UniXNU-xring-o1-common`](https://github.com/liang1228/UniXNU-xring-o1-common) | XRING O1 共享 SoC 内核驱动（含 `XringVcodec` v2.6 / `XringBt` v2.7a / `XringSensors` v2.4 / `XringPerf` v2.7、11 组 Host TDD）与 XNU 补丁 `01`..`10` | `e0a326f57a` |
| [`liang1228/NativeMaliMetal`](https://github.com/liang1228/NativeMaliMetal) | 独立原生 Darwin `arm64e` Mali CSF v13 Metal V2 编译器与运行时（含 `wave2.9q..3.0h` 1 MiB WC slab 与 11 项 Host TDD，零 Vulkan 运行时依赖） | `a353fdb965` |
| [`liang1228/uefi-violin`](https://github.com/liang1228/uefi-violin) | 11.75 GiB Bank 1 EDK II (`ViolinPkg`) 固件、VNPDISK2 IEEE CRC-32、XHEE Hyplog 与离线充电保护 | `3d3c271134` |
| [`liang1228/UniXNU-usb-mirror`](https://github.com/liang1228/UniXNU-usb-mirror) | USB-C 实时画面镜像、串口日志流与远程反向控制（作为 `modules/usb-mirror` 子模块挂载） | `main` |

## `native-mali-metal/` — 原生 `Metal → Immortalis-G925 (CSF v13)` 架构与进度

- [native-mali-metal/README.md](native-mali-metal/README.md)：XRING O1 / Immortalis-G925 MC16（`PAN_ARCH=13`、`GPU_ID=0xd8300015`）硬件基线、`NativeMaliMetalV2.bundle` 分层架构、`.nmvalhall` v7/ABI 11 契约、Wave 3 优化与已确认负结果
- [native-mali-metal/TODO_TRACKER.md](native-mali-metal/TODO_TRACKER.md)：四仓进度状态与分项验证（构建 / 单测 / 实机）跟踪表、后续 `macOS 27.3` 与 120 Hz 优先项

## `platform/` — XRING O1 启动参数、运行时旋钮与硬件红线

- [platform/BOOT_ARGS_AND_INVARIANTS.md](platform/BOOT_ARGS_AND_INVARIANTS.md)：核心与 Wave 3 `boot-args`、USB CDC `diag.*`/`knob.*`、38.4→24.0 MHz 虚拟 Timebase、4 低音保护、`PRJ-067`..`PRJ-070`、TrustZone 围栏与 `boot_b` 安全刷写红线

## `reports/` — 开源收口与验证快照

- [reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md](reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md)：2026-12-18 Wave 3.0a..3.0i 收口、`VCodec/BT/Sensors/Cryptex/X925/Metal` 里程碑、`15/15` 像素门控与 `wave3.0h/3.0i vs Android 17` 实机基准对照
- [reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md](reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md)：2026-12-12 Wave 2 四仓开源收口、Format 2 官方校验、GitHub Actions `Porting record` 绿灯与历史实机参考快照
