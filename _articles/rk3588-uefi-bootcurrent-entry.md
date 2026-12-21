---
title: Which UEFI entry booted this RK3588? Trace BootCurrent to an EFI partition
description: Match the selected boot entry to a GPT partition and loader path from a running UEFI Linux system.
excerpt: Match the selected boot entry to a GPT partition and loader path from a running UEFI Linux system.
translation_key: rk3588-uefi-bootcurrent-entry
slug: rk3588-uefi-bootcurrent-entry
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- RK3588
- UEFI
- GPT
image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp
social_image: /assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry-share.webp
social_image_alt: BootCurrent selects an entry whose GPT identifier can be matched to an EFI partition
---

With eMMC and NVMe both installed, a successful boot says little about which EFI entry won. Read the firmware variables first, then match the partition on Linux. The mounted root filesystem is a separate observation.

## Read the selected entry

Confirm /sys/firmware/efi exists and run efibootmgr -v. BootCurrent identifies the selected entry. BootOrder lists the usual sequence, while BootNext requests a one-time choice and may already be cleared. The example commands only read state.

```bash
test -d /sys/firmware/efi && efibootmgr -v
lsblk -o NAME,PARTUUID,FSTYPE,MOUNTPOINTS
```

![BootCurrent selects an entry whose GPT identifier can be matched to an EFI partition](/assets/engineering-notes-20261208/rk3588-uefi-bootcurrent-entry.webp)

## Match it to storage

If BootCurrent is 0004 and BootOrder is 0001,0004, inspect Boot0004. For an HD(...,GPT,...)/File(...) device path, match the GPT identifier against PARTUUID in lsblk. Record the loader filename. A filesystem UUID identifies a different object.

Two disks cloned from the same whole-disk image can have identical PARTUUIDs. Resolve ambiguity using the controller device path, physical slot and drive serial number, and record that duplicate identifiers were present.

## Report what the evidence establishes

Save the time, entry number, partition and loader path. A vendor-specific entry may not expose a mappable partition. An EFI loader partition alone does not locate earlier firmware stages or the root filesystem ultimately selected by the loader.

## Technical references and further reading

- [efibootmgr · UEFI Boot Manager](https://github.com/rhboot/efibootmgr)
- [Rockchip UEFI Developer Guide](/articles/207-rockchip-uefi/)
