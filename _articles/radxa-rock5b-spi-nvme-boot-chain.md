---
title: 'Booting Radxa ROCK 5B from NVMe: what the SPI bootloader does'
description: In the ROCK 5B independent NVMe boot solution officially described by Radxa, SPI NOR saves the boot program and SSD saves the system.
excerpt: In the ROCK 5B independent NVMe boot solution officially described by Radxa, SPI NOR saves the boot program and SSD saves the system. Writing a good image for the SSD is only part of the story. When judging "cannot boot from NVMe", you should first find where the boot chain stops.
translation_key: radxa-rock5b-spi-nvme-boot-chain
slug: radxa-rock5b-spi-nvme-boot-chain
lang: en
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Writing a good image for the SSD is only part of the story. When judging "cannot boot from NVMe", you should first find where the boot chain stops.

## Let the serial port answer two questions

Cold boot to see if early boot appears and if NVMe devices can be discovered. If you can see the SSD after entering Linux with the help of an SD card, it means that this operating environment can access it. This does not prove that the bootloader in SPI can also boot from this disk.

## Mark where each paragraph comes from

Record the boot program version, kernel source, root partition location and exact disk model. If the card can be booted but the card cannot be removed, first check whether the boot program is borrowed from the card or the root partition also comes from the card. The manufacturer's instructions and available recovery media should be retained before replacing the startup program.

## How to transfer this experience

The same boot chain diagram can also be drawn on other RK3588 boards, but the SPI configuration, tools and images should be taken from the corresponding manufacturer. Which solution Sige7 uses must be verified according to the startup instructions of its own board type.

## Card insertion and card removal are recorded separately

| Test status | The most useful facts |
| --- | --- |
| Card cold start | Who provides the boot and where the root partition comes from |
| Install only NVMe cold boot | Can early boot find the disk? |
| Linux is running | Which NVMe can the current system enumerate? |
| Power outage recovery | Whether to still start from the predetermined combination |

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Radxa ROCK 5B official FAQ](https://docs.radxa.com/en/rock5/rock5b/faq)
- [Rockchip boot firmware and tools](https://github.com/rockchip-linux/rkbin)

## Related questions

- [After cloning Orange Pi from SD to SSD, which drive is actually running Linux?](/articles/orange-pi-cloned-ssd-root-uuid/)
- [Radxa ROCK 5B won’t boot from SD: telling Maskrom and Loader apart](/articles/radxa-maskrom-loader-enumeration/)
