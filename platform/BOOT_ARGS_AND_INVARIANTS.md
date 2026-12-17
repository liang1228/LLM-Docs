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
| `violin_sched_policy=1` / `violin_x925_1t=1\|0` | `policy=3` / `1` | `07-xring-o1-sched-x925.patch`：`sched_clutch` `policy=3`（X925 `cpu8..9` 1T 优先路由，`UT/BG` 隔离至 `E` 核 `cpu0..3`），传 `=0` 可立即回退 |
| `violin_ssbs=1\|0` / `violin_crypto=1\|0` / `violin_ccidx=1\|0` | 启用 (`1`) | `06-xring-o1-bcm2837-perf.patch`：`arm64e` SSBS/CRYPTO 与 64 位 CCIDX（识别 16 MiB DSU LLC），支持按项 `=0` 关闭 |
| `violin_idle_tlb=core\|all` / `violin_idle_pop=1\|0` / `violin_io_flush_skip=1\|0` / `violin_ui_tg=1\|0` | `core` / `1` | `06-xring-o1-bcm2837-perf.patch`：核内 idle TLB 失效、E 核优先唤醒、I/O 刷新跳过及 `backboardd`/`SpringBoard`/`WindowServer` UI `thread_group` |
| `cryptex-vfs-disable=1` | 默认关闭 | 紧急回退 `09-xring-o1-cryptex-vfs-shared-region.patch`（`kern.dyld_flags` bit 3 清除与非 union `bindfs` Cryptex 共享缓存放行） |
| `bt-disable=1` / `shub-disable=1` | 默认关闭 | 分别回退 `XringBt`（v2.7a）与 `XringSensors`（v2.4 SensorHub PL320 IPC）驱动初始化 |

## 2. USB Dual-CDC 实时诊断与热调参（`diag.*` / `knob.*`）

- 常用诊断指令：`diag.ab`、`diag.hyplog`、`diag.audio.hw`、`diag.sensors`、`diag.top`、`diag.spi9`、`diag.bt`、`diag.fc_usb`、`diag.perf120`、`diag.wave30c`、`diag.wave30e`、`diag.wave30h`。
- 热调参：`knob.list` / `knob.set <key>=<val>`：
  - Wave 3 默认启用：`vcodec.d5500=1`、`bt.enable=2`（`READY(15)`）、`sensors.shub=1`（`rot=3`）、`perf120.v95_ddr=1`（9600 Mbps DDR / 1594 MHz L3 / 1200 MHz GPU）、`perf120.fastfb_skip=1`、`perf120.mali_pa_flush=1`、`perf120.v26_smooth=1`。
  - **基准测试专用旋钮 `perf120.bench_opp=0|1`**：日常必须保持 `0`；仅在受控跑分期间启用并由 `run_violin_benchmark.py` 自动复原，带硬件温控 Fail-Closed 熔断（`SoC >= 75 °C` 或 `batt >= 41.0 °C` 立即撤档）。
  - 其余常用旋钮：`fc.usb_opt=0/1`、`audio.hw`；USB 调试连线期间切勿开启 `usb.host=1`（切换 Host 模式会立即断开 CDC 串口）。
- 一键重启：`reboot.bootloader`（进 Fastboot）、`reboot.android`（安全切回原厂 Android `slot a`）。

## 3. 硬件与系统红线汇总

1. **GPU 页表与映射（`PRJ-068` / `PRJ-069`）**：LPAE 页表必须 `SH=3`（Inner Shareable）；`IOConnectMapMemory64` 必须 `0x401u`（WriteCombine）；`05-xring-o1-pmap-wc-and-sh-inner.patch` 确保 `SH_INNER_MEMORY (0x3)` 与 `pmap_wc_fix` 原子叠加。
2. **音频 4 低音保护**：`XringAudio` v1.6 死守 `active_play_mask=0x2B`、`AMP_HPF_PCM_EN=1`、`WD_MODE=0` 及非 union 2-bundle HAL 覆盖（仅保留 `ViolinAudioPlugIn.driver` + `BTAudioHALPlugin.driver`）。
3. **背光防回退**：双 `KTZ8866A@0x11` 必须合入 `XringBacklightFixCore.h` 且不改动 `0x08` 偏置位。
4. **`com.apple.locationd` 与 `airplayd` 禁用、`bluetoothd` 恢复**：`violin_launchd_patch.py` 保持 `locationd`（24A446 98% CPU PAC 死循环）与 `airplayd`（24A446 看门狗超时）禁用，同时恢复 `bluetoothd`/`BlueTool` 配合 `10-xring-o1-hvg-sysctl-bt.patch` 正常上线。
5. **严禁合入 `wave3.0f` Track 2 实验对象**：experimental Track 2 VM/pager objects 在 24A446 实机上会导致 `Text page corruption` 与自发重启，已从所有公开仓彻底排除；Cryptex 动态库共享缓存仅使用已验证的 `09-xring-o1-cryptex-vfs-shared-region.patch`。
6. **禁止访问安全围栏寄存器**：`dwuart3@0xEC118000` 与 `UFS_SECURITY@0x0CC` 均为 TrustZone 保护区，访问会立即触发外部中止。
7. **只刷非活动槽 `boot_b`**：保留原厂 96 MiB `boot_b` 备份，严禁触碰 `boot_a`、`vendor_boot_a`、`xhee_a/b` 或 GPT。
