---
title: Can an RK3588 board use NVMe and SATA at the same time?
description: When the purchase form lists the three capabilities of PCIe, SATA, and USB, you should further ask where they are connected to the board.
excerpt: When the purchase form lists the three capabilities of PCIe, SATA, and USB, you should further ask where they are connected to the board. The high-speed physical channels of Rockchip SoC may be reused, and the traces, jumpers and device tree on the board jointly determine what can be enabled in the end. The chip block diagram can only answer the first level.
translation_key: rk3588-combo-phy-concurrency
slug: rk3588-combo-phy-concurrency
lang: en
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

The high-speed physical channels of Rockchip SoC may be reused, and the traces, jumpers and device tree on the board jointly determine what can be enabled in the end. The chip block diagram can only answer the first level.

## Check the connector back to the physical channel

Mark the connector number, schematic network name, controller, PHY number and gating method starting from the target storage port. Do the same thing with the second interface. If the two items fall on the same group of high-speed signals, check whether they are selected through switches and whether the selection is completed during production or operation.

## Verify with two independent pieces of evidence

Check the PCIe enumeration and storage device topology on the known image, and then read and write files with a single interface and two interfaces working simultaneously. Enumerating to two controllers does not prove that both disks can transmit stably. During acceptance, the negotiation rate and kernel retraining information are saved.

## How to write the complete machine specifications

Provide a verified connector combination to the outside world, such as "This configuration uses M.2 as the system disk, and the data disk is connected from the USB box." Keep track of board revisions and images used to prevent customers from adding up the number of selectable channels to the total number of interfaces available at the same time.

## Concurrent interface record example

| The combination to be verified | Check the drawings first | Check the running status again |
| --- | --- | --- |
| NVMe and the second disk | Whether the same PHY is reused | Is it stable to read and write two disks at the same time? |
| USB camera and USB hard drive | Whether to share the uplink | Whether the frame is dropped when copying files during video recording |
| Network port and storage | Wiring and power supply | Whether to reconnect during continuous transmission |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [RK3576 vs RK3588: choosing an ArmSoM board for edge Linux](https://blog.armsom.org/articles/002-rk3576-vs-rk3588-edge-linux/)
- [User story: ArmSoMNAS, a modular portable NAS built on Sige7](https://blog.armsom.org/articles/armsomnas-sige7-portable-nas/)

## Related questions

- [Planning a two-drive NAS on Raspberry Pi 5 or ArmSoM Sige7](/articles/pi5-sige7-nas-wiring/)
- [Choosing an M.2 SSD for NanoPi R5S: protocol, length and clearance](/articles/friendlyelec-r5s-nvme-length-bus/)
