---
title: Sige7 NAS backups. Why does an identical disk image take 6 GiB more?
description: Two disk images on an ArmSoM Sige7 can return the same bytes while occupying different amounts of storage. Compare file length and allocated space with GNU du.
excerpt: Two disk images on an ArmSoM Sige7 can return the same bytes while occupying different amounts of storage. Compare file length and allocated space with GNU du.
translation_key: sige7-nas-sparse-image-copy-space
slug: sige7-nas-sparse-image-copy-space
lang: en
date: '2026-12-14'
author: ArmSoM Editorial
category: storage
products:
- Sige7
tags:
- Sige7
- NAS
- Linux
image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image: /assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp
social_image_alt: Both example images are 8 GiB long. The backup has 6 GiB more allocated.
---

## Choose a consistent copy

Pause writes or use a consistent snapshot. This example compares `disk.img` with `/mnt/backup/disk.img`. A network share can translate the block counts reported to clients. Repeat the measurements on the NAS host’s underlying filesystem when possible.

## Interpret 8 GiB versus 2 GiB

Holes in a sparse image read as zeros and typically require no data blocks. Suppose the source has a logical length of 8 GiB and occupies 2 GiB. A copier that writes those holes as ordinary zeros can allocate all 8 GiB at the destination. SHA-256 can still match.

![Both example images are 8 GiB long. The backup has 6 GiB more allocated.](/assets/engineering-notes-e-20261214/sige7-nas-sparse-image-copy-space-en.webp)

*Both example images are 8 GiB long. The backup has 6 GiB more allocated.*

```bash
du -B1 --apparent-size -- disk.img /mnt/backup/disk.img
du -B1 -- disk.img /mnt/backup/disk.img
sha256sum -- disk.img /mnt/backup/disk.img
```

## Rehearse with one image

If the target supports sparse files, try GNU `cp --sparse=always` with a fresh destination name. Repeat the size and digest checks. Before migrating the collection, restore a sample in isolation and verify the partition table and essential files.

Budget for a fully expanded copy on the first run. With only 5 GiB free on the target, an 8 GiB image that consumes 2 GiB at the source can still run out of space during copying.

**Does the entire difference represent holes?**

Compression, shared blocks and allocation units also affect the numbers. A single du result cannot predict the space reclaimed by deleting a snapshot.

## References and further reading

- [ArmSoM Sige7 · Product page](https://www.armsom.org/sige7) · [Hardware documentation](https://docs.armsom.org/armsom-sige7)
- [User story: ArmSoMNAS, a modular portable NAS built on Sige7](/articles/armsomnas-sige7-portable-nas/)
- [GNU coreutils · du](https://manpages.debian.org/trixie/coreutils/du.1.en.html)
- [GNU coreutils · cp](https://manpages.debian.org/trixie/coreutils/cp.1.en.html)
