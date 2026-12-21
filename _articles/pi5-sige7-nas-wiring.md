---
title: Planning a two-drive NAS on Raspberry Pi 5 or ArmSoM Sige7
description: To connect the system disk, data disk and wired network at the same time, the purchase list should include adapter boards, power cords and fixings.
excerpt: To connect the system disk, data disk and wired network at the same time, the purchase list should include adapter boards, power cords and fixings. The PCIe expansion path of the Raspberry Pi 5 is different from the M.2 interface on the Sige7 board, and the chassis space, cabling, and maintenance requirements for the two configurations will also change.
translation_key: pi5-sige7-nas-wiring
slug: pi5-sige7-nas-wiring
lang: en
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The PCIe expansion path of the Raspberry Pi 5 is different from the M.2 interface on the Sige7 board, and the chassis space, cabling, and maintenance requirements for the two configurations will also change.

## Take inventory along three paths

Draw the paths from the boot medium to the CPU, the data disk to the host, and the network port to the switch. Circle the USB bridge, PCIe adapter board, and shared uplink port on the diagram. When two disks pass through the same USB hub, even if each can run the single-disk test, it is necessary to make up for the test of dual disks working at the same time.

## A bandwidth account that is easily ignored

Taking the Gigabit network as an example, 1 Gbit/s divided by 8 is 125 MB/s. Actual file transmission also has protocol overhead. If you only have one gigabit client, consider network and small file access before deciding whether to pay more for a faster disk. Dual-client or local disk-to-disk replication is another experiment.

## Leave space for changing disks

Determine whether the disk rack can be disassembled individually, whether the original data volume can be identified after a power outage, and how to restore the configuration after the system disk is damaged. The Sige7 case of ArmSoMNAS is suitable for observing the overall machine layout, and the final throughput must be measured using its own disks, power supplies, and networks.

## Double disk NAS will be priced separately when purchasing.

| Parts | Raspberry Pi 5 solution | ArmSoM Sige7 solution |
| --- | --- | --- |
| System and startup | Define boot media and include cost | Confirm the boot media supported by the selected image |
| The first NVMe | Includes PCIe adapter board and cable | Check the disk length and fixings of the onboard M.2 |
| The second disk | Check bridge box and power supply | Check the actual available ports and power supply |
| Chassis | Check the net height of HAT and hard disk | Check the clearance between the back of the disk and the bottom plate |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Raspberry Pi 5 Product Specifications](https://www.raspberrypi.com/products/raspberry-pi-5/)
- [User story: ArmSoMNAS, a modular portable NAS built on Sige7](https://blog.armsom.org/articles/armsomnas-sige7-portable-nas/)

## Related questions

- [NanoPi R6C or R6S for a compact NAS: choosing between storage and Ethernet ports](/articles/friendlyelec-r6c-r6s-storage-trade/)
- [Orange Pi NAS copies large files quickly but opens photos slowly: what to test before switching to Sige7](/articles/orange-pi-smb-fast-big-slow-small/)
