---
title: Radxa PCIe network card appears in lspci but has no network interface
description: The PCIe bus can read the device identification, which only proves that the link has completed partial enumeration.
excerpt: The PCIe bus can read the device identification, which only proves that the link has completed partial enumeration. In order for Linux to generate a network interface, the driver that supports the device also needs to be successfully bound and initialized. When the ROCK or ArmSoM expansion network card does not appear, first retain two sets of evidence of the device and driver.
translation_key: radxa-pcie-enumerates-no-interface
slug: radxa-pcie-enumerates-no-interface
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige7
tags:
- Radxa
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

In order for Linux to generate a network interface, the driver that supports the device also needs to be successfully bound and initialized. When the ROCK or ArmSoM expansion network card does not appear, first retain two sets of evidence of the device and driver.

## Check binding relationship

Use lspci -nnk to record device and vendor IDs, candidate kernel modules, and actual drivers used. Then use ip -br link to check whether interfaces with different names are generated. If the driver is missing, troubleshoot based on the current image kernel configuration and module version. If it has been bound, check the initialization log and firmware request.

## Exclude only the interface being removed

On devices running containers or virtual networks, interfaces may have been assigned to other network namespaces. First identify the new network card on the clean system, and then restore the business configuration. Also distinguish between "no interface" and "interface exists but no network cable is plugged in".

## Confirm speed and long-term stability

Plug in known good cables and switches, and read the negotiated rate, error count, and long-term transmission results. Record the board type, network card chip ID, driver and kernel version when delivered, so that there is a basis for subsequent replacement of retail network cards with the same name.

## Check PCIe network card and driver

~~~sh
lspci -nnk
ip -br link
journalctl -k -b
~~~

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [PCIe E Key interface of Radxa ROCK 5A](https://docs.radxa.com/en/rock5/rock5a/getting-started/interface-usage/pcie-e-key)
- [Linux kernel PCI device interface](https://docs.kernel.org/PCI/sysfs-pci.html)

## Related questions

- [Choosing an M.2 E Key wireless module for Radxa ROCK 5A](/articles/radxa-rock5a-m2-e-key-wifi/)
- [Choosing an M.2 SSD for NanoPi R5S: protocol, length and clearance](/articles/friendlyelec-r5s-nvme-length-bus/)
