---
title: 升级 Rockchip Driver Assistant 后，Windows 为什么还在用旧驱动？
description: 升级工具包后，先看当前 RockUSB 设备绑定的 INF。Windows 会先比较匹配排名，同分时才比较驱动日期和版本。
excerpt: 升级工具包后，先看当前 RockUSB 设备绑定的 INF。Windows 会先比较匹配排名，同分时才比较驱动日期和版本。
translation_key: rockusb-windows-driver-rank-inf
slug: rockusb-windows-driver-rank-inf
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- RockUSB
- Windows
- PnPUtil
image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image: /assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp
social_image_alt: 示例中旧包的排名数值更小，因此优先匹配。
---

## 先选中这次连接的设备

让板卡保持在同一种下载模式。在设备管理器的“详细信息”中复制“设备实例路径”，把它粘贴到下面的提示处。在支持这些选项的 Windows 10 2004 或更新版本上，用管理员终端对照两份清单。第一条列出第三方驱动包，第二条把范围缩小到这一个实例。

```powershell
pnputil /enum-drivers
$id = Read-Host 'Device instance path'
pnputil /enum-devices /instanceid "$id" /drivers
```

## 读懂两个 oem 编号

假设仓库里同时有 `oem14.inf` 和 `oem37.inf`。后者日期更新，前者的匹配排名数值更小。Windows 会优先选择前者。示意图里的数值只演示排序，实际报告请保留完整的十六进制值。

![示例中旧包的排名数值更小，因此优先匹配。](/assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp)

*示例中旧包的排名数值更小，因此优先匹配。*

## 把版本追到板卡上

在“驱动程序”页记录提供商、日期和版本，再从“详细信息”抄下 INF 名称。把这四项和实例路径放在同一行。若新包连候选列表都进不去，先核对硬件 ID、系统架构和板卡当前模式。

排查顺序可以再缩短。先看新 INF 是否进了驱动仓库，再看它能否匹配当前实例，最后才比较排名。卡在第一步就查安装记录，卡在第二步就核对硬件 ID。三步都通过后再测 RKDevTool 能否识别板卡。

**两台电脑上的 `oem14.inf` 一定相同吗？**

这个编号由本机分配。跨工位比较时，请用原始 INF 名称、提供商、驱动日期和版本对照。保留工作正常的工位记录，后续复测就有参照。

## 技术资料与延伸阅读

- [Rockchip Driver Assistant 装好了，RKDevTool 为什么还找不到板？](/zh/articles/rockusb-windows-setupapi-log/)
- [DriverAssitant 5.13：Windows Rockusb 与 ADB 驱动安装排查](/zh/articles/rockchip-tool-driver-assistant/)
- [Microsoft · Driver selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-the-driver-selection-process)
- [Microsoft · PnPUtil](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
