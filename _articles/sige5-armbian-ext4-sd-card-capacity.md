---
title: Larger microSD, same 8 GiB root on the Sige5. Where did Armbian’s space go?
description: Compare the card, the root partition and ext4 in that order. The first large drop in capacity tells you which boundary to inspect.
excerpt: Compare the card, the root partition and ext4 in that order. The first large drop in capacity tells you which boundary to inspect.
translation_key: sige5-armbian-ext4-sd-card-capacity
slug: sige5-armbian-ext4-sd-card-capacity
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige5
tags:
- Sige5
- Armbian
- ext4
image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image: /assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp
social_image_alt: In this example the large drop is between card and partition. Sizes are approximate.
---

## Make sure you measured the card

On the Sige5, ask `findmnt` what backs the root mount. If it points to NVMe, df is describing a different device. This example assumes ext4 directly on a partition. Include any encryption or volume manager layers in your own map.

## Put three readings side by side

A 59.5 GiB card with an 8 GiB partition and a 7.8 GiB filesystem leaves most space outside that partition. Check what follows it and whether free space is adjacent. A 58 GiB partition with the same 7.8 GiB filesystem instead points to the ext4 growth step.

Normalize units before comparing. A nominal 64 GB is about 59.6 GiB in binary units. This cannot explain an 8 GiB root partition. The commands print bytes, so compare SIZE in `lsblk` with the total column in df.

![In this example the large drop is between card and partition. Sizes are approximate.](/assets/engineering-notes-e-20261214/sige5-armbian-ext4-sd-card-capacity-en.webp)

*In this example the large drop is between card and partition. Sizes are approximate.*

```bash
findmnt -no SOURCE,FSTYPE /
lsblk -b -o NAME,TYPE,SIZE,FSTYPE,MOUNTPOINTS
df -B1 -T /
```

## Save the boundaries before resizing

Back up the data and record the start sector, end sector and mount source. `resize2fs` only resizes the filesystem. Extending to the end of the card could overwrite a recovery partition. Use the image’s supported expansion procedure and repeat the read-only checks.

**Why is Avail much smaller than Size?**

Check Used and the filesystem’s reserved blocks. Compare total sizes to diagnose expansion. Logs and application data also affect free space.

## References and further reading

- [ArmSoM Sige5 · Product page](https://www.armsom.org/sige5) · [Hardware documentation](https://docs.armsom.org/armsom-sige5)
- [Where is Armbian actually running on an ArmSoM Sige5?](/articles/sige5-identify-root-filesystem/)
- [Linux · lsblk](https://manpages.debian.org/trixie/util-linux/lsblk.8.en.html)
- [e2fsprogs · resize2fs](https://manpages.debian.org/trixie/e2fsprogs/resize2fs.8.en.html)
