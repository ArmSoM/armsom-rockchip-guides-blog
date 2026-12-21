---
title: Choosing an M.2 E Key wireless module for Radxa ROCK 5A
description: The connector can be inserted, and only the appearance and key position problems are solved.
excerpt: The connector can be inserted, and only the appearance and key position problems are solved. When choosing ROCK 5A wireless expansion, you should also check the bus, module driver, antenna and chassis fixing points actually laid out in the slot. The same procurement approach applies when selecting extensions for ArmSoM, but slot capabilities need to be verified independently.
translation_key: radxa-rock5a-m2-e-key-wifi
slug: radxa-rock5a-m2-e-key-wifi
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

When choosing ROCK 5A wireless expansion, you should also check the bus, module driver, antenna and chassis fixing points actually laid out in the slot. The same procurement approach applies when selecting extensions for ArmSoM, but slot capabilities need to be verified independently.

## Disassemble Wi-Fi and Bluetooth

The two functions of a combination card may use different buses. Compare the motherboard interface description and module data sheet to write down the required connections for Wi-Fi and Bluetooth respectively. If the wireless network is available but Bluetooth does not appear, first check the bus and firmware corresponding to Bluetooth instead of attributing the problem to the entire card being damaged.

## Use enumeration information to inspect goods

After powering on, check the PCIe and USB device lists respectively, and record the device identification, bound driver and firmware name requested by the kernel. If it can be enumerated but cannot connect to the Internet, then confirm the radio frequency settings, antenna and network configuration. Keep bus enumeration and networking tests separately.

## Procurement according to final use environment

If a device requires a Bluetooth peripheral that scans a barcode, it actually completes the pairing and continuously transmits once while letting Wi-Fi work. Only through the combination of wireless throughput tests, it cannot be proved that both functions can be used in the entire machine.

## Inventory PCIe and USB sub-functions respectively

~~~sh
lspci -nnk
lsusb -t
rfkill list
~~~

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [PCIe E Key interface of Radxa ROCK 5A](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux Kernel USB Documentation](https://docs.kernel.org/driver-api/usb/index.html)

## Related questions

- [Radxa PCIe network card appears in lspci but has no network interface](/articles/radxa-pcie-enumerates-no-interface/)
- [Orange Pi 5B Wi-Fi drops inside a metal case: testing antenna placement](/articles/orange-pi-5b-wifi-cabinet-antenna/)
