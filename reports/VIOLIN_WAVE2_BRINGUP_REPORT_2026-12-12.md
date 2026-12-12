# `violin` Wave 2 开源整理与验证快照（2026-12-12）

> **Language**: 简体中文 | [English](../en/reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md)

本快照记录 `violin`（小米平板 7S Pro / O81A / XRING O1 / Immortalis-G925 MC16，`iPadOS 27.0.1 24A446`）截至 `2026-12-12` 的四仓 Format 2 开源收口结果、主机门禁数据与历史实机基线对照。

## 1. 四仓基线与验证摘要

| 仓库 | 提交 SHA | Host TDD / 官方校验结果 | 脱敏审计 |
| --- | --- | --- | --- |
| `liang1228/uefi-violin` | `3d3c271134112473363ab51a3f62996f451a2383` | `ViolinChargerCore` 114/114（GCC ASan+UBSan / Clang UBSan-trap / G++ C++17），AArch64 freestanding 0 未定义、最大栈深 `240 B` | 0 违规 |
| `liang1228/UniXNU-xring-o1-common` | `9fb8bdd7cfe299d5a22e6126dcf82cacd4525fe0` | 35/35 Host TDD 全绿（含 `test_audio_v16` 215/215、`test_perf120` 7,099 项、Wi-Fi/PCIe 8 套件、BT 14/14、VCodec 10/10、FastCharge v2.2 与 7 项 AArch64 freestanding），新增 2 个 XNU 补丁 0 fuzz 干跑通过 | 0 违规 |
| `liang1228/NativeMaliMetal` | `ad0d5848f782250ebacef237d307bdb4a46cbe42` | 7/7 套件全绿（公开无语料模式与 24A446 语料模式均通过，全部二进制 `has_assert_fail=True`、`forbidden_ldd=0`、`libpandecode-arch-v13` 零错误） | 0 违规 |
| `liang1228/UniXNU-violin` | `177ab746bd5a514edd3bf613ae658d896841c425` | `scripts/package.sh` 与上游模板字节一致，`porting-record.py check` 独立与 `--base origin/main` 均 14/14 通过，`dtc` 生成 `6918 B` DTB，`./unixnu` 解析 `ipados-27.0.1-24A446`（83 补丁）与 `macos-27.3-26C5035r` 双配置通过，`plugin_schema` / `violin_launchd_patch` / `test_ipawatch_v2` 45/45 通过 | 0 违规 |

## 2. 历史实机关键指标（`boot_b` 实测参考）

- **Stage-9C / 9D 硬件 Metal 加速**：Stage-9C 24/24 PASS，Stage-9D 26/26 PASS，8 线程复测累计 `7,820` 次硬件提交、`0` GPU MMU Fault，DPU 双缓冲 `rdma_err=0`，90 帧呈递耗时 `8.55–12.80 ms`。
- **Wave 2.5 `NativeMaliMetal` v3.2 通用优化**：IOSurface 空闲 BO LRU 扩展至 `128 entries / 192 MiB`（OOM 感知回收+重试），YCbCr 空闲池扩至 `192 MiB`，大 BO 池扩至 `6 slots / 96 MiB`，双行 4:2:0 NEON 色度复用内核与 Q13 标量参考 100% 比特精确。
- **Wave 2.7 虚拟 24 MHz Timebase 与音频 v1.6**：无除法 `38.4 → 24.0 MHz (×5/8)` 缩放与 RT 最小量子提升消除 `CoreAudio` 断音与 `KERN_INVALID_ARGUMENT`，`XringAudio` v1.6 + 2-bundle HAL 保持 4 低音保护红线。
- **合规剥离范围**：开源四仓仅包含纯开源硬件驱动、原生 Metal 图形栈、音频 HAL 与调试工具，不含任何闭源 DRM/商店补丁或 OEM/Apple 二进制；5 项必需 OEM 固件仅在 `UniXNU-violin/proprietary-files.txt` 登记来源、尺寸与 SHA-256。

## 3. 远端公开交付与 CI 核验

- 全部 4 个代码仓已推送至 `https://github.com/liang1228/*`，`liang1228/UniXNU-violin` 已添加 `unixnu` topic。
- 上游 `UniXNU/UniXNU/.github/workflows/porting-record.yml@main`（`Device documentation`）首次运行即 `completed / success`（https://github.com/liang1228/UniXNU-violin/actions/runs/48982854050）。
