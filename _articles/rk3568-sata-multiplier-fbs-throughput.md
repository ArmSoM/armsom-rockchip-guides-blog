---
title: Four SATA disks appear on RK3568 but reads do not scale fourfold
description: A port multiplier can put four disks behind one native SATA link. Trace the wiring before tuning FIS-based switching, or FBS.
excerpt: A port multiplier can put four disks behind one native SATA link. Trace the wiring before tuning FIS-based switching, or FBS.
translation_key: rk3568-sata-multiplier-fbs-throughput
slug: rk3568-sata-multiplier-fbs-throughput
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige3
tags:
- RK3568
- SATA
- FBS
image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image: /assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp
social_image_alt: Add concurrent reads over one interval. The sum of individual peaks is only a reference.
---

## Identify the controller

Follow the schematic from the host through the multiplier to the drives. Check transport and negotiated speeds below. USB bridges and separate PCIe controllers need a different analysis. The Sige3 M.2 slot does not accept SATA SSDs.

## Measure the same interval

Read equal test files from each disk individually. Repeat concurrently with the same block size, direct reads and duration. Keep per-drive throughput, latency and reset logs. If each drive reads 200 MB/s alone and 125 MB/s together, their simultaneous total is 500 MB/s.

```bash
lsblk -d -o NAME,TRAN,MODEL
dmesg | grep -Ei 'ahci|pmp|fbs|sata link|reset'
```

![Add concurrent reads over one interval. The sum of individual peaks is only a reference.](/assets/fae-engineering-20261215/rk3568-sata-multiplier-fbs-throughput-en.webp)

*Add concurrent reads over one interval. The sum of individual peaks is only a reference.*

## Choose the next check

If rates are balanced and the total plateaus, review the shared link and FBS. Rockchip’s RK356X notes cover the kernel driver and device tree for 4.19 and 5.10, with U-Boot settings to check on 6.1. Swap a persistent laggard with another bay to see whether the fault follows the disk.

The same 500 MB/s can hide a fault. A split of 200, 150, 140 and 10 MB/s warrants investigating the fourth path first.

**Can FBS create four uplinks?**

It can improve scheduling across drives. The host link remains shared. Investigate power, cables and multiplier reset first if the link keeps resetting.

## References and further reading

- Rockchip · Linux SATA V2.4.0 · RK-KF-YF-148 · pp. 3–5, 9–10
- [ArmSoM Sige3](https://www.armsom.org/sige3) · [Sige3 Hardware documentation](https://docs.armsom.org/armsom-sige3)
- [Complete Rockchip Linux SATA Developer Guide: DTS, U-Boot, Rate Limits and FBS](/articles/104-rockchip-sata/)
- [Linux · libATA](https://docs.kernel.org/driver-api/libata.html)
