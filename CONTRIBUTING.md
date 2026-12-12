# `violin` 开发进度更新与 LLM-Docs 维护规范

> **Language**: 简体中文 | [English](en/CONTRIBUTING.md)

本规范沿用 [`UniXNU/LLM-Docs`](https://github.com/UniXNU/LLM-Docs) 协作标准，适用于 `liang1228/LLM-Docs` 及关联的 `liang1228/UniXNU-violin`、`liang1228/UniXNU-xring-o1-common`、`liang1228/NativeMaliMetal`、`liang1228/uefi-violin` 与 `liang1228/UniXNU-usb-mirror` 仓库。

## 1. PR `Draft` 门禁与跨仓联动

1. **自测通过前一律 `Draft`**：涉及内核、GPU、显示、音频、电源或 UEFI 的代码 PR，在 Agent 或人类开发者完成与改动范围匹配的构建/单测/实机自测前必须保持 `Draft`。
2. **状态与验证分离**：严禁把“代码已提交/构建通过/单测通过”写成“实机已通过”；所有进度条目分开列明 `进度状态`、`构建`、`单测`、`实机` 与 `证据类型`。
3. **负结果必入档**：硬件边界、失败尝试、性能负收益与闭源系统限制必须归档到对应文档，防止后续重复踩坑。

## 2. 双语、脱敏与安全红线

- **双语 1:1 镜像**：中文文档放根目录对应路径，英文镜像放 `en/` 下同路径，并在顶部保留双向语言切换链接。
- **严格脱敏**：禁止写入个人用户名、本机绝对路径、设备序列号、内网 IP、SSH 密钥、账号凭据或闭源固件/Apple 二进制。
- **刷机安全边界**：`EDK2-XRING` 已移除 `fastboot boot`；文档中所有真机刷写说明仅允许指向非活动槽 `boot_b` 且须强调保留原厂 `boot_b` 备份，严禁触碰 `boot_a`、`vendor_boot_a`、`xhee_a/b` 或 GPT 分区。
- **提交标题格式**：采用 `Docs: Capitalized complete sentence`（首词大写，末尾不加句号）。
