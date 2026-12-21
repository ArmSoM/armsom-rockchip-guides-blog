---
title: 'Choosing an M.2 SSD for NanoPi R5S: protocol, length and clearance'
description: M.2 is part of the form factor specification, and you cannot judge whether a disk is usable based on the slot photo alone.
excerpt: M.2 is part of the form factor specification, and you cannot judge whether a disk is usable based on the slot photo alone. When adding storage to NanoPi R5S, first check the board's corresponding revised version of the slot protocol, supported size and fixed position, and then check the disk's material information. Moving to ArmSoM also requires review.
translation_key: friendlyelec-r5s-nvme-length-bus
slug: friendlyelec-r5s-nvme-length-bus
lang: en
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

When adding storage to NanoPi R5S, first check the board's corresponding revised version of the slot protocol, supported size and fixed position, and then check the disk's material information. Moving to ArmSoM also requires review.

## Fill in M.2 and NVMe separately

The compatibility table respectively writes the key position, bus protocol, disk length, screw hole, single side or double side and heat dissipation margin. M.2 SATA and PCIe NVMe have different controllers even though they look similar. The board-side PCIe capability will also limit the negotiation results, and the sequential speed on the disk packaging can only be used as a reference.

## Verify identification first, then install business

Start from the existing available system, read the PCIe and block device list, and confirm the disk model and link status. If the new disk does not have a file system, it will not automatically become a shared directory. First confirm the identity of the test disk to be operated, and keep an independent backup of the original business data.

## Retest shutdown and power-on

Run typical read and write loads in the final chassis and record temperatures and anomalies. Shut down and power off normally, and then confirm that the disk is stably recognized. If hot restart is visible and cold restart is occasionally invisible, the power supply and timing should be further checked.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPi R5S manual](https://wiki.friendlyelec.com/wiki/index.php/NanoPi_R5S)
- [Linux kernel PCI device interface](https://docs.kernel.org/PCI/sysfs-pci.html)

## Related questions

- [Can an RK3588 board use NVMe and SATA at the same time?](/articles/rk3588-combo-phy-concurrency/)
- [Booting Radxa ROCK 5B from NVMe: what the SPI bootloader does](/articles/radxa-rock5b-spi-nvme-boot-chain/)
