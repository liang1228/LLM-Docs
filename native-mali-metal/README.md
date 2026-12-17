# `violin`（XRING O1 / Immortalis-G925 MC16）原生 Mali Metal 与图形显示架构

> **Language**: 简体中文 | [English](../en/native-mali-metal/README.md)

本文档记录小米平板 7S Pro（`violin` / `O81A` / 玄戒 `XRING O1`，ARM **Immortalis-G925 MC16**，`PAN_ARCH=13`，`GPU_ID=0xd8300015`，`3200×2136 @ 120 Hz`，`iPadOS 27.0.1 24A446` `arm64e`）的原生 Metal 图形栈（`NativeMaliMetalV2.bundle`）、`XringMaliCsf` 内核驱动、120 Hz 显示/音频/电源契约及已确认负结果。

当前进度、分项验证结果与待办事项见 [TODO_TRACKER.md](TODO_TRACKER.md)，Wave 3 实机与主机验证快照见 [../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md](../reports/VIOLIN_WAVE3_BRINGUP_REPORT_2026-12-18.md)（早期 Wave 2 基线见 [../reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md](../reports/VIOLIN_WAVE2_BRINGUP_REPORT_2026-12-12.md)）。

## 1. 硬件契约与实测基线

| 项目 | 实测规格 |
| --- | --- |
| 目标设备与系统 | Xiaomi Pad 7S Pro（`violin` / `O81A`），`iPadOS 27.0.1 (24A446)`，`xnu-12377.121.6` `RELEASE_ARM64_BCM2837` 32-kext `MH_FILESET` |
| CPU 与时钟 | 10 核 `arm64e`（`2× Cortex-A520 + 6× Cortex-A725 + 2× Cortex-X925`），GIC-700（`0xEBC00000`/`0xEBC80000`），硬件 `CNTFRQ_EL0 = 38.4 MHz`（无除法 `×5/8` 虚拟缩放至 `24.0 MHz`） |
| 内存窗口 | 16 GiB LPDDR5X；Bank 1 连续 `11.75 GiB` UEFI 窗口（`PcdSystemMemorySize = 0x2F0000000`），XNU `owned_memory_size = 8 GiB`（`0x200000000`），`kern.maxvnodes = 32768` |
| GPU 硬件 | ARM Immortalis-G925 MC16（Mali Valhall / CSF `PAN_ARCH=13`，`GPU_ID = 0xd8300015`，MMIO `0xE9F80000`）；内核通道 `XringMaliCsf` v2 + `AGXAccelerator` |
| 显示扫描输出 | `3200×2136 @ 120 Hz`，DPU RCH9 线性扫描输出（`BGRX8888`，`stride = 12800 B`）+ 双 `KTZ8866A@0x11` 背光 + 双缓冲硬件翻转 |
| 管线缓存契约 | `.nmvalhall` 持久化缓存（`format_version = 7`，`abi_version = 11`） |
| 运行时依赖边界 | 零运行时 Vulkan Loader / PanVK / `metal2vulkan-runtime` / `libLLVM` 共享库依赖；仅编译期静态链接 Mesa NIR/Valhall 编译器归档 |

## 2. 分层架构与多仓职责

```text
iPadOS 27.0.1 (arm64e) 用户态
  └─ liang1228/NativeMaliMetal (NativeMaliMetalV2.bundle)
       ├─ objc/NativeMaliMetalV2/   ObjC++ Metal 前端（128 项 / 192 MiB OOM 感知 IOSurface LRU、P1 流畅度与 M1/M2 去闪）
       ├─ runtime/                  命令计划层、大 BO 回收池（6×96 MiB）、1 MiB WC 小缓冲 slab、Defect A2 队列同步、双行 NEON YCbCr
       ├─ cache/                    .nmvalhall 管线缓存（v7 / ABI 11）
       ├─ csf-mali/                 Mali CSF v13 命令流发射器（经 libpandecode-arch-v13 验证，11/11 Host TDD）
       └─ compiler/ + air-to-nir/   Apple AIR / .metallib -> NIR -> Mali Valhall v13（含 360° 竖屏 blit 旋转）
                 │
                 ▼ (XringMaliCsf wire ABI / IOConnectMapMemory64 0x401u WC + SH_INNER_MEMORY)
XNU arm64e 内核层
  ├─ liang1228/UniXNU-xring-o1-common  XringMaliCsf v2.6b、XringUfs、XringAudio v1.6、XringWifi/Bt v2.7a/Sensors v2.4/VCodec v2.6/Perf v2.7 + XNU 补丁 01..10
  └─ liang1228/UniXNU-violin           Format 2 board.toml / feeds.toml / dts / porting.toml / Audio HAL / perf-suite 与用户态诊断工具
                 │
                 ▼ (11.75 GiB Bank 1 + VNPDISK2 IEEE CRC-32 + XHEE Hyplog)
UEFI 引导层
  └─ liang1228/uefi-violin             ViolinPkg (Mu_Basecore CLANGPDB) + 离线充电保护
```

## 3. 核心工程契约与已确认负结果（防重复排查）

| 编号 / 主题 | 根因与现象 | 结论与硬约束 |
| --- | --- | --- |
| `PRJ-068` LPAE 共享属性 | Mali CSF GPU 页表未设 `SH=3`（Inner Shareable）时，GPU 读到陈旧页表或命令流触发 MMU Fault | 强制 LPAE 页表项设置 `SH=3`；修复后 Stage-9C/9D 实机 7,820 次硬件提交 `0` MMU Fault |
| `PRJ-069` XNU 内存映射属性 | `IOConnectMapMemory64` 未使用 `0x401u`（WriteCombine）导致用户态与 CSF 队列一致性破坏 | 所有用户态共享环形区统一使用 `0x401u` WC 映射 |
| `PRJ-070` Mesa `bifrost_nir.c` | Valhall v13 着色器编译路径越界/断言问题导致复杂着色器失败 | 已在编译器管线修复，全部 7 项 Host TDD 强制开启 Mesa `__assert_fail` + ASan/UBSan + `libpandecode-arch-v13` |
| `PRJ-067` `backboardd` 与撕裂 | `CA_DISABLE_ASYNCHRONOUS` 与未受队列保护的空白帧翻转会导致 `push_surface` 断言或撕裂 | 空白帧与渲染帧统一走同一 DPU 双缓冲/完成队列；长时交互无撕裂与重连仍保持独立回归验收项 |
| `38.4 → 24.0 MHz` 虚拟 Timebase | XRING O1 硬件定时器为 `38.4 MHz`，24A446 `CoreAudio` 存在 `24 MHz` 内联假设与 1200 ticks 实时量子下限 | 必须同时合入 `03-xring-o1-thread-policy-rt-fix.patch` 与 `04-xring-o1-timebase-24mhz.patch`（`×5/8` 无除法缩放，带 `timebase-hz=0` 回退） |
| `com.apple.locationd` PAC 死循环 | 24A446 上 `locationd` 开机触发 2 次 `EXC_ARM_PAC_FAIL` 后第 3 次占满 98% CPU 阻塞多进程 | 保持 `com.apple.locationd` 禁用；IMU 自动旋转走 `ViolinHidInput` 独立路径，不依赖 `locationd` |
| 4 低音扬声器保护与 2-bundle HAL | 放开全部通道或保留 8 个未用原厂 HAL 会导致音频路由冲突或低音过驱风险 | `XringAudio` v1.6 死守 `active_play_mask=0x2B`、`AMP_HPF_PCM_EN=1`、`WD_MODE=0` 及非 union 2-bundle HAL 覆盖 |
| TrustZone 安全围栏寄存器 | 访问物理 `dwuart3@0xEC118000` 或 `UFS_SECURITY@0x0CC` 触发同步外部异常 `ESR=0x96000010` | 全程禁用物理 UART3（仅用双环 `ramoops` + USB CDC），禁止读取 `0x0CC` |
| 刷机安全边界 | `EDK2-XRING` 已移除 `fastboot boot` | 仅允许在保留原厂 `boot_b` 完整备份后刷写非活动槽 `boot_b`，严禁触碰 `boot_a`、`vendor_boot_a`、`xhee_a/b` 或 GPT |

## 4. 关联开源仓库与提交基线（Wave 3.0a..3.0i 本地待推送 / 基准基线）

| 组织 / 仓库 | 状态 | 本地已验证提交 SHA |
| --- | --- | --- |
| `liang1228/uefi-violin` | 已推送至 `main`（Wave 3 无变更） | `3d3c271134112473363ab51a3f62996f451a2383` |
| `liang1228/UniXNU-xring-o1-common` | Wave 3.0i 本地已验证并提交至 `main` | `e0a326f57aad388505d33d65205cf6815718e444` |
| `liang1228/NativeMaliMetal` | Wave 3.0h 本地已验证并提交至 `main` | `a353fdb9656be66bffd669381cb12099e7bcc1c0` |
| `liang1228/UniXNU-violin` | Wave 3.0i 本地已验证并提交至 `main`（`Porting record` 14 区全过） | `7d5224d649f1add18b41a8dd5e268463e3717e48` |
