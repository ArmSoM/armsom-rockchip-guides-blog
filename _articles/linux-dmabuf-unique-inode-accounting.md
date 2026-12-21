---
title: How much Linux DMA-BUF memory is exported? Count unique inodes
description: Measure the logical size of shared buffers without billing the same object to the camera and display twice.
excerpt: Measure the logical size of shared buffers without billing the same object to the camera and display twice.
translation_key: linux-dmabuf-unique-inode-accounting
slug: linux-dmabuf-unique-inode-accounting
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: linux
products: []
tags:
- Linux
- DMA-BUF
- inode
image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp
social_image: /assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting-share.webp
social_image_alt: Two references to a 4 MiB buffer and one 2 MiB object yield 6 MiB after deduplication
---

A camera process and a display process can hold references to the same buffer. Adding sizes per file descriptor inflates the total. Define the scope and sample time, then count each visible exported object once.

## Find the available kernel view

With CONFIG_DMABUF_SYSFS_STATS, the kernel may expose one directory per inode under /sys/kernel/dmabuf/buffers. Read size and exporter_name for each. If the directory is unavailable, check configuration and permissions. A missing interface is not a zero measurement.

```bash
root=/sys/kernel/dmabuf/buffers
for obj in "$root"/*; do
  [ -r "$obj/size" ] || continue
  bytes=$(cat "$obj/size") || continue
  exporter=$(cat "$obj/exporter_name") || continue
  printf '%s\t%s\t%s\n' "${obj##*/}" "$bytes" "$exporter"
done
```

![Two references to a 4 MiB buffer and one 2 MiB object yield 6 MiB after deduplication](/assets/engineering-notes-20261208/linux-dmabuf-unique-inode-accounting.webp)

## Account for three references

Suppose two processes reference inode 410 at 4 MiB, and inode 411 occupies 2 MiB. Per-reference addition gives 10 MiB. The two unique objects account for 6 MiB in that sample. Do not combine inode numbers across reboots or distant snapshots.

An exporter groups objects by origin and does not identify every consumer. If a camera exports eight objects and a display imports three of them, the two interfaces can legitimately show different object counts.

## Compare phases

Sample before capture, while streaming and after shutdown. Group logical bytes by exporter and check whether they fall. Objects can disappear during enumeration, so a scan is not atomic. Private process memory, physical residency and free CMA space are different measurements.

## Technical references and further reading

- [Linux kernel · DMA-BUF statistics](https://docs.kernel.org/driver-api/dma-buf.html)
- [Linux kernel · procfs](https://docs.kernel.org/filesystems/proc.html)
- [Rockchip Linux DMA-BUF: Memory Leaks, IOVA and Peak Usage Debugging](/articles/084-rockchip-linux-dmabuf/)
