---
layout: default
title: "Horizon Summary: 2026-12-14 (ZH)"
date: 2026-12-14
lang: zh
---

> 从 31 条内容中筛选出 1 条重要资讯。

---

1. [一加平板 2 Pro 成功启动原生 Apple Silicon macOS](#item-1) ⭐️ 8.0/10

---

<a id="item-1"></a>
## [一加平板 2 Pro 成功启动原生 Apple Silicon macOS](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) ⭐️ 8.0/10

GitHub 上的一个逆向工程项目（yzddmr6/onepluspad-2pro-macos）让一台基于高通骁龙芯片的安卓平板——一加平板 2 Pro——成功启动了原生的 Apple Silicon 版 macOS。特别之处在于，该项目的 README 并非一串 shell 命令，而是写成给 AI agent harness 使用的提示词；同时，也有人为同一台平板提供了配套的 Linux 发行版。 让苹果的 ARM64 macOS 内核与启动链跑在非苹果的高通硬件上，是一项技术难度很高的操作系统移植工作，比传统 x86 黑苹果走得更远，因为它必须应对苹果基于 iBoot 的启动流程，而不是 UEFI。这也体现出业余逆向工程的一个新趋势：人们开始用 AI agent harness 来驱动平台移植实验，README 本身甚至就是一段 agent 提示词。 该项目面向一加平板 2 Pro，这台设备采用骁龙 8 Elite 芯片、16GB 内存和 512GB 存储；该项目属于小众的爱好者级尝试，短期内实用价值有限。社区中另有一个独立项目（JohnTheFarm3r/erhai-distro）为同一设备提供了 Linux 选项，评论者还感叹：一个项目的安装片段竟然是 agent 提示词，而不是 shell 命令，这在以往非常罕见。

hackernews · subtlemuffins · 12月13日 21:00 · [社区讨论](https://news.ycombinator.com/item?id=50881180)

**背景**: Apple Silicon Mac 的启动方式和 x86 PC 或 Intel Mac 完全不同：它不依赖 UEFI/EFI 固件与 boot.efi，而是使用苹果自家的 iBoot 引导程序以及更接近 iPhone 的设备树模型，因此在非苹果的 ARM 硬件上运行 macOS，就等于要重新实现或模拟苹果的启动流程。一加平板 2 Pro 是 2025 年的安卓平板（2025 年 5 月发布），搭载高通骁龙 8 Elite，配备 13.2 英寸屏幕、12140mAh 电池，最高 16GB 内存与 512GB 存储，属于与苹果硬件毫无渊源的 ARM64 平台。黑苹果项目长期致力于在非官方的 x86 硬件上运行 macOS，而这项工作把同样的思路搬到了 ARM 设备上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gsmarena.com/oneplus_pad_2-13210.php">OnePlus Pad 2 - Full tablet specifications - GSMArena.com OnePlus Pad 2 OnePlus Pad 2 Pro - Full tablet specifications - GSMArena.com OnePlus Pad 2 - Wikipedia [THE LAB] OnePlus Pad 2: The Productivity Powerhouse ... OnePlus Pad 2 2024 - Specifications</a></li>
<li><a href="https://superuser.com/questions/1750813/bootable-device-not-being-recognised-by-m1-mac">macos - Bootable device not being recognised by M1 mac - Super User</a></li>
<li><a href="https://github.com/riftaway7-code/anathema">GitHub - riftaway7-code/anathema: Anathema boots Apple 's native...</a></li>

</ul>
</details>

**社区讨论**: Hacker News 上的评论（约 203 个赞、92 条评论）对这种“软件随处可见地运行”的时代感到着迷，也有人感叹如今自己只能旁观而无暇动手实验。有人追问在操作系统移植过程中，AI agent 如何自主地在目标硬件上验证启动进展；有人质疑这台平板在美国根本买不到；还有人补充了 Linux 移植版的信息；少数评论则指出中国开发者做“干净的重新实现”已成惯例，并怀疑其经济价值。

**标签**: `#macOS`, `#ARM`, `#OS bringup`, `#AI agents`, `#reverse engineering`, `#hackintosh`

---