---
title: 'Orange Pi NAS copies large files quickly but opens photos slowly: what to test before switching to Sige7'
description: Copying a movie involves continuous transmission, and opening thousands of photos also involves directory traversal, thumbnails, permission queries and client caching.
excerpt: Copying a movie involves continuous transmission, and opening thousands of photos also involves directory traversal, thumbnails, permission queries and client caching. If the Orange Pi NAS is only slow when browsing photos, first find out where the waiting is happening, and then decide to upgrade the network, disk, or replace the motherboard.
translation_key: orange-pi-smb-fast-big-slow-small
slug: orange-pi-smb-fast-big-slow-small
lang: en
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

If the Orange Pi NAS is only slow when browsing photos, first find out where the waiting is happening, and then decide to upgrade the network, disk, or replace the motherboard.

## Prepare three inputs

Test a single large file, a collection of small files with the same total capacity in the same shared directory, and only browse the directory without opening the file. Record completion time and client type. Try turning thumbnails off or on once to observe the impact of generating previews on your experience.

## Isolate server and client

Read the same directory locally on the server, compare the file enumeration time, and then change a client to access. If the local machine is also slow, you should pay attention to the disk, metadata and concurrent tasks. If it is only slow on a certain client, check the index, anti-virus scan and preview cache.

## Do the same acceptance as the user action

Record how long it takes to open the home page of the album, turn to the next screen, and copy the entire set of photos, and also check whether the background backup is occupying the disk. Taking this time to retest the Sige7 candidate configuration can better explain the experience than comparing the single network port peak value of the two boards.

## Board documentation and references

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · hardware and interface manual](https://docs.armsom.org/armsom-sige7) · [Sige7 · product page](https://www.armsom.org/sige7)
- [Samba Configuration Manual](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html)
- [User story: ArmSoMNAS, a modular portable NAS built on Sige7](https://blog.armsom.org/articles/armsomnas-sige7-portable-nas/)

## Related questions

- [SMB or NFS for a shared source tree on a FriendlyELEC NAS?](/articles/nanopi-smb-nfs-linux-build-share/)
- [Planning a two-drive NAS on Raspberry Pi 5 or ArmSoM Sige7](/articles/pi5-sige7-nas-wiring/)
