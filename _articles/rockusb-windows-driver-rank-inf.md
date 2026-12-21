---
title: Why does Windows keep an older RockUSB driver after a Driver Assistant update?
description: Check the INF bound to the connected board. Windows compares driver rank first, then uses date and version to break ties.
excerpt: Check the INF bound to the connected board. Windows compares driver rank first, then uses date and version to break ties.
translation_key: rockusb-windows-driver-rank-inf
slug: rockusb-windows-driver-rank-inf
lang: en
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
social_image_alt: The older package wins this example because its numerical rank is lower.
---

## Start with one device instance

Keep the board in one download mode. In Device Manager, open Details and copy Device instance path. Paste it at the prompt below. Use an elevated terminal on Windows 10 version 2004 or later. The first listing inventories third-party packages. The second narrows the search to that particular device.

```powershell
pnputil /enum-drivers
$id = Read-Host 'Device instance path'
pnputil /enum-devices /instanceid "$id" /drivers
```

## Read the two OEM numbers

Suppose the store contains `oem14.inf` and `oem37.inf`. The second package is newer, but the first has the lower numerical rank. The first wins. The diagram uses simplified ranks to illustrate the ordering. Keep the full hexadecimal values in your report.

![The older package wins this example because its numerical rank is lower.](/assets/engineering-notes-e-20261214/rockusb-windows-driver-rank-inf-en.webp)

*The older package wins this example because its numerical rank is lower.*

## Trace the version back to the board

Record provider, date and version from the Driver tab, plus the INF name from Details. Keep them next to the instance path. If the new package never appears as a candidate, compare its supported hardware IDs and architecture with the current device and download mode.

Narrow the fault in three passes. Is the new INF in the store? Does it match this instance? Does it win the ranking? Check installation logs at the first failure and hardware IDs at the second. Once the binding is correct, test detection in RKDevTool.

**Does `oem14.inf` identify the same package on two PCs?**

Windows assigns that number locally. Compare original INF name, provider, driver date and version across stations. Keep a record from a known working station for the next test.

## References and further reading

- [Rockchip Driver Assistant is installed. Why is RKDevTool still empty?](/articles/rockusb-windows-setupapi-log/)
- [DriverAssitant 5.13: install Rockusb and ADB drivers on Windows](/articles/rockchip-tool-driver-assistant/)
- [Microsoft · Driver selection](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/overview-of-the-driver-selection-process)
- [Microsoft · PnPUtil](https://learn.microsoft.com/en-us/windows-hardware/drivers/devtest/pnputil-command-syntax)
