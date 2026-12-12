# XRING O1（`violin`）启动参数、诊断旋钮与硬件红线参考

> **Language**: 简体中文 | [English](../en/platform/BOOT_ARGS_AND_INVARIANTS.md)

## 1. 核心 XNU 启动参数（`board.toml [payload] kernel_args`）

| 参数 | 默认值 / 示例 | 作用与回退 |
| --- | --- | --- |
| `serial=3 debug=0x10a violin_ramoops=1` | 启用 | 将 XNU 控制台写入 `0xA0040000` 双环 `ramoops`，严禁启用物理 `dwuart3@0xEC118000`（TrustZone 外部中止 `ESR=0x96000010`） |
| `xring-wdt-kick=1` | 启用 | 定时喂狗 `DW_APB_WDT0@0xEC00C000`，跨越 XRING O1 256 秒硬件看门狗复位 |
| `timebase-hz=<hz>` | 自动 `38.4→24.0 MHz` | `04-xring-o1-timebase-24mhz.patch` 虚拟 24 MHz Mach Timebase；设 `timebase-hz=0` 可立即回退未缩放时钟 |
| `vsync=120 vsync-fixed=1 early-retire=1` | 启用 | 120 Hz 显示刷新率与快速呈现路径 |
| `touch-orient=4` | `4` | Novatek `NVT-36536` 触控坐标系 Y 轴翻转以匹配 `3200×2136` 横屏显示 |
| `kt_fixed_zones=120 use_contiguous_hint=0` | 启用 | 适配 32-kext `MH_FILESET` 与 8 GiB XNU 窗口的内存区配置 |

## 2. USB Dual-CDC 实时诊断与热调参（`diag.*` / `knob.*`）

- 常用诊断指令：`diag.ab`、`diag.hyplog`、`diag.audio.hw`、`diag.sensors`、`diag.top`、`diag.spi9`、`diag.bt`、`diag.fc_usb`。
- 热调参：`knob.list` / `knob.set <key>=<val>`（例如 `fc.usb_opt=0/1` 回退快充 v2.2、`audio.hw` 控制音频路径）；USB 调试连线期间切勿开启 `usb.host=1`（切换 Host 模式会立即断开 CDC 串口）。
- 一键重启：`reboot.bootloader`（进 Fastboot）、`reboot.android`（安全切回原厂 Android `slot a`）。

## 3. 硬件与系统红线汇总

1. **GPU 页表与映射（`PRJ-068` / `PRJ-069`）**：LPAE 页表必须 `SH=3`（Inner Shareable）；`IOConnectMapMemory64` 必须 `0x401u`（WriteCombine）。
2. **音频 4 低音保护**：`XringAudio` v1.6 死守 `active_play_mask=0x2B`、`AMP_HPF_PCM_EN=1`、`WD_MODE=0` 及非 union 2-bundle HAL 覆盖（仅保留 `ViolinAudioPlugIn.driver` + `BTAudioHALPlugin.driver`）。
3. **背光防回退**：双 `KTZ8866A@0x11` 必须合入 `XringBacklightFixCore.h` 且不改动 `0x08` 偏置位。
4. **`com.apple.locationd` 保持禁用**：避免 24A446 开机 2 次 `EXC_ARM_PAC_FAIL` 后 98% CPU 死循环阻塞系统守护进程。
5. **禁止访问安全围栏寄存器**：`dwuart3@0xEC118000` 与 `UFS_SECURITY@0x0CC` 均为 TrustZone 保护区，访问会立即触发外部中止。
6. **只刷非活动槽 `boot_b`**：保留原厂 96 MiB `boot_b` 备份，严禁触碰 `boot_a`、`vendor_boot_a`、`xhee_a/b` 或 GPT。
