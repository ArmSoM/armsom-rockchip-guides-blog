---
title: After cloning Orange Pi from SD to SSD, which drive is actually running Linux?
description: Just plugging in a new disk and being able to boot it does not necessarily mean that the root file system comes from the new disk.
excerpt: Just plugging in a new disk and being able to boot it does not necessarily mean that the root file system comes from the new disk. The bootloader, kernel, and root filesystem may each come from different media, and a full-disk clone may copy the same partition ID. After completing the Orange Pi or ArmSoM storage migration, you need to confirm layer by layer.
translation_key: orange-pi-cloned-ssd-root-uuid
slug: orange-pi-cloned-ssd-root-uuid
lang: en
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The bootloader, kernel, and root filesystem may each come from different media, and a full-disk clone may copy the same partition ID. After completing the Orange Pi or ArmSoM storage migration, you need to confirm layer by layer.

## Find out the object being mounted

Use findmnt / to view the root mount source, and then use lsblk -o NAME,MODEL,SIZE,FSTYPE,UUID,PARTUUID,MOUNTPOINTS to map to the physical media. If the current system's lsblk lacks a field, you can remove the field and check again. Keep the logos of the original card and the new disk side by side.

## Identifying "seemingly successful" situations

If two file systems have the same UUID, when the system searches by identification, it may hit a different medium than expected. First back up and find out which identifier is used for the boot configuration, and then synchronize and update the relevant startup and mount configurations after adjustment. Avoid modifying the only available original card during power-on troubleshooting.

## Record two results respectively

Under the boot topology supported by the device, verify the location of the root file system and the boot media on which boot depends. If the design originally requires booting on the card and running on the SSD, both should be clearly marked on the maintenance order to avoid accidentally pulling out the boot card on site.

## Check the running root partition and device identification

~~~sh
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,MODEL,SIZE,UUID,PARTUUID,MOUNTPOINTS
cat /proc/cmdline
~~~

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [lsblk manual source code of util-linux](https://github.com/util-linux/util-linux/blob/master/lsblk-cmd/lsblk.8.adoc)
- [Orange Pi official system build warehouse](https://github.com/orangepi-xunlong/orangepi-build)

## Related questions

- [Booting Radxa ROCK 5B from NVMe: what the SPI bootloader does](/articles/radxa-rock5b-spi-nvme-boot-chain/)
- [Orange Pi cannot find rootfs after an SD card change: reading the boot log](/articles/orange-pi-sd-boot-rootfs-panic/)
