# `violin`（XRING O1）开源化进度与验证跟踪表

> **Language**: 简体中文 | [English](../en/native-mali-metal/TODO_TRACKER.md)

本表按 [CONTRIBUTING.md](../CONTRIBUTING.md) 第 4 节要求，将**进度状态**与**分项验证结果（构建 / 单测 / 实机）**严格分离记录。

## 1. 阶段进度与验证矩阵

| 模块 / 任务 | 进度状态 | 验证结果（构建 / 单测 / 实机） | 证据类型 | 适用基线与备注 |
| --- | --- | --- | --- | --- |
| `uefi-violin` 11.75 GiB + VNPDISK2 CRC-32 + 离线充电 | 已推送 | 构建：历史 CLANGPDB 通过；单测：通过（114/114 + AArch64 栈深 240 B）；实机：历史 `boot_b` 通过，整理仓待复测 | 构建/单测 + 历史单轮实机 | `liang1228/uefi-violin@3d3c271134` |
| `UniXNU-xring-o1-common` Wave 2 驱动（9 组）+ XNU 补丁 `03`/`04` | 已推送 | 构建：补丁 `0` fuzz 干跑通过；单测：通过（35/35 含 7 项 AArch64 freestanding）；实机：历史 Wave 2 通过，整理仓待整包复测 | 构建/单测 + 历史单轮实机 | `liang1228/UniXNU-xring-o1-common@9fb8bdd7cf` |
| `NativeMaliMetal` 独立仓（折叠 `v3.2`） | 已推送 | 构建：通过；单测：通过（7/7 Mesa Asserts-ON + ASan/UBSan + `libpandecode-arch-v13`，公开与语料双模式 `forb_ldd=0`）；实机：历史 Stage-9C/9D 与 Wave 2.5 `v3.2` 通过，独立仓打包待复测 | 构建/单测 + 历史实机 | `liang1228/NativeMaliMetal@ad0d5848f7` |
| `UniXNU-violin` Format 2 合规收口与 14 区 `porting.toml` | 已推送 | 构建：DTS `6918 B` 编译通过；单测：通过（`porting-record.py` 14/14 含 `--base origin/main`、`./unixnu` iPadOS 27 / macOS 27 解析、`plugin_schema`、`violin_launchd_patch`、`test_ipawatch_v2` 45/45）；实机：待推送后复测 | 构建/单测 | `liang1228/UniXNU-violin@177ab746bd`，已彻底剥离 FairPlay/AppStore 与私有固件 |
| `UniXNU-violin` 上榜 `unixnu.com/zh/devices/` | 待处理 | 构建：未验证；单测：本地 `porting-record.py` 通过；实机：不适用 | 构建/单测 | 已添加 `unixnu` topic 且 `Porting record` CI 绿灯通过，等待 `sync-devices.yml` 定时扫描 |
| `macOS 27.3 (26C5035r)` `NativeMaliMetal` 扩展与实机启动 | 进行中 | 构建：Format 2 `os_overrides` 解析通过；单测：不适用；实机：未验证 | 设计推断 + 配置解析 | 参考 `native-metal/MACOS_METAL_BUNDLE_CONTRACT.md` 补齐 macOS 私有 SPI |
| `PRJ-067` 长时交互无撕裂与重连回归 | 进行中 | 构建：通过；单测：通过；实机：部分通过（静态/短程 DPU 双缓冲通过，长时触控交互待补完） | 单轮实机 | 详见 [README.md](README.md) 第 3 节 |

## 2. 下一步优先项

1. 按依赖顺序推送 `uefi-violin` → `UniXNU-xring-o1-common` → `NativeMaliMetal` → `UniXNU-violin`，为 `UniXNU-violin` 添加 `unixnu` GitHub topic，并确认 `Porting record` CI 工作流全绿。
2. 从公开整理仓干净检出完成一轮端到端 10 核 QEMU 与实机 `boot_b` 回归，回填本表实机状态后再考虑将本 `LLM-Docs` PR 从 `Draft` 转为 `Ready for Review`。
3. 对标 `native-metal/MACOS_METAL_BUNDLE_CONTRACT.md` 与 `native-metal/SHENG_120FPS_ROADMAP.md`，推进 `NativeMaliMetal` 的 macOS 27.3 SPI 覆盖与 120 Hz 尾延迟收敛。
