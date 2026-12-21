---
title: RK3588 boots a new NVMe image but still shows the old U-Boot
description: Linux on a Sige7 can change while the first serial banner stays the same. Trace the loader, kernel and root filesystem separately before deciding whether an update failed.
excerpt: Linux on a Sige7 can change while the first serial banner stays the same. Trace the loader, kernel and root filesystem separately before deciding whether an update failed.
translation_key: rk3588-nvme-image-uboot-version-spi-nor
slug: rk3588-nvme-image-uboot-version-spi-nor
lang: en
date: '2026-12-15'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- RK3588
- NVMe
- SPI NOR
- U-Boot
image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image: /assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp
social_image_alt: The serial banner identifies the loader build while the mount table identifies the active root.
---

## Capture the console from power-on

In the RK3588 layout with SPI NOR as the boot medium and NVMe as the system disk, BootROM reads the first stage from NOR. U-Boot later brings up PCIe to find the SSD. Check that your Sige7 uses this layout. Save the SPL and U-Boot banners, selected boot entry and kernel load location.

## Match the root mount to a partition

These commands only read state. Match the root source to its partition UUID and compare it with the serial boot arguments. For an overlay or mapped volume, follow the underlying devices. The running kernel version alone cannot identify the loader medium.

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -o NAME,TYPE,PARTUUID,UUID,MOUNTPOINT
cat /proc/cmdline
cat /proc/mtd
```

![The serial banner identifies the loader build while the mount table identifies the active root.](/assets/fae-engineering-20261215/rk3588-nvme-image-uboot-version-spi-nor-en.webp)

*The serial banner identifies the loader build while the mount table identifies the active root.*

## Check what the release was meant to change

A root filesystem update can leave both banners intact. If the console stops during NVMe discovery, inspect PCIe support and the embedded device tree in that U-Boot build first. Replacing the Linux filesystem again is unlikely to change discovery.

For example, if the console shows a kernel loaded from eMMC and the root PARTUUID points to NVMe, replacing the kernel file on the SSD will have no effect. Record both locations in the release checklist.

**Does a missing `/proc/mtd` rule out NOR?**

No. Check the schematic, kernel MTD configuration and SPI NOR probe log. Verify recovery access and a board-specific backup before considering a loader update.

## References and further reading

- Rockchip · Dual Storage V1.4.0 · RK-KF-YF-461 · pp. 3, 5, 10–11
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [Complete Rockchip Dual-Storage Guide: NOR + EMMC/NVMe, PCIe EP, Packaging and OTA](/articles/102-rockchip-dual-storage/)
- [Linux · findmnt](https://man7.org/linux/man-pages/man8/findmnt.8.html)
