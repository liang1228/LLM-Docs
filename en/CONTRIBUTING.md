# `violin` Progress Updates & LLM-Docs Maintenance Guidelines

> **Language**: [简体中文](../CONTRIBUTING.md) | English

These guidelines adopt [`UniXNU/LLM-Docs`](https://github.com/UniXNU/LLM-Docs) conventions for `liang1228/LLM-Docs` and companion repositories (`liang1228/UniXNU-violin`, `liang1228/UniXNU-xring-o1-common`, `liang1228/NativeMaliMetal`, `liang1228/uefi-violin`, and `liang1228/UniXNU-usb-mirror`).

## 1. PR `Draft` Gate & Cross-Repo Sync

1. **Keep PRs in `Draft` Until Self-Tested**: Any PR modifying kernel, GPU, display, audio, power, or UEFI behavior must remain `Draft` until matching build, unit-test, and hardware checks pass.
2. **Separate Status from Evidence**: Never report build/unit-test passes as on-device verification; track `Progress Status`, `Build`, `Unit Test`, `On-Device`, and `Evidence Type` independently.
3. **Archive Negative Results**: Always record hardware limits, failed experiments, regressions, and closed-source constraints so future contributors avoid dead ends.

## 2. Bilingual, Sanitization & Safety Rules

- **1:1 Bilingual Mirror**: Keep Simplified Chinese at the repository root and identical paths under `en/` with top language switcher links.
- **Strict Sanitization**: Never commit personal usernames, local absolute paths, device serial numbers, LAN IPs, SSH keys, credentials, or OEM/Apple binaries.
- **Flashing Safety Boundary**: `EDK2-XRING` omits `fastboot boot`; document inactive `boot_b`-only flashing with a verified stock `boot_b` backup and never touch `boot_a`, `vendor_boot_a`, `xhee_a/b`, or GPT.
- **Commit Subject Format**: Use `Docs: Capitalized complete sentence` (no trailing period).
