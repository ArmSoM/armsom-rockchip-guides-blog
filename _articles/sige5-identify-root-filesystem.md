---
title: "Where is Armbian actually running on an ArmSoM Sige5?"
description: "Trace the mounted root filesystem to microSD, eMMC or NVMe, and test whether the Sige5 can start with the card removed."
excerpt: "Trace the mounted root filesystem to microSD, eMMC or NVMe, and test whether the Sige5 can start with the card removed."
translation_key: "sige5-identify-root-filesystem"
slug: "sige5-identify-root-filesystem"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: ["Sige5"]
tags: ["Armbian", "Sige5", "eMMC", "NVMe"]
image: "/assets/rk3576/sige5.webp"
social_image: "/assets/rk3576/sige5.webp"
social_image_alt: "ArmSoM Sige5 single-board computer"
---

You insert a newly written microSD card, power up the Sige5 and find your old applications on the desktop. Start with the device mounted at `/`. A file manager listing the card or an SSD only proves Linux can see that device.

![ArmSoM Sige5 single-board computer](/assets/rk3576/sige5.webp)

## Trace the mounted filesystem

```bash
findmnt -no SOURCE,FSTYPE,OPTIONS /
lsblk -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS,MODEL,UUID,PARTUUID
cat /proc/cmdline
```

Read the first line, then follow its partition up the device tree in the second command. A root on `/dev/nvme0n1p2` belongs to that NVMe drive. For `mmcblk0p2`, first identify what `mmcblk0` is on this boot. Device numbering depends on the kernel and probe order. For encrypted or LVM volumes, follow the mapping down to the physical disk. If the output says `overlay`, check whether the shell is inside a container.

## Tell SD and eMMC apart

```bash
for dev in /sys/block/mmcblk[0-9]*; do
  [ -r "$dev/device/type" ] || continue
  printf '%s  ' "${dev##*/}"
  cat "$dev/device/type"
done
```

Look for `SD` or `MMC`, then match the name, capacity and board configuration to your mounted partition. A whole-disk clone can leave two devices with identical filesystem or partition UUIDs. If the kernel command line names one of these IDs, cross-check which device actually mounted.

## Test the claim you need to make

For an application whose data should be on SSD, run `findmnt -T /var/lib` with the application's real data path. To qualify card-free boot, keep a known working recovery card, shut down cleanly, remove the card and cold-boot with the same power supply. Capture the serial boot log and repeat the three commands. Root on NVMe and independent boot are two distinct findings, and the second one requires its own test. [Sige5 hardware guide](https://docs.armsom.org/armsom-sige5) · [Armbian getting started](https://docs.armbian.com/User-Guide_Getting-Started/)
