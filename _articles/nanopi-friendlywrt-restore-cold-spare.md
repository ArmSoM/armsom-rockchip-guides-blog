---
title: 'Restoring a FriendlyWrt gateway onto a cold spare: what the backup must contain'
description: A configuration compressed package may be able to restore routing rules, but it may not contain the originally installed plug-ins, private certificates or device-specific files.
excerpt: A configuration compressed package may be able to restore routing rules, but it may not contain the originally installed plug-ins, private certificates or device-specific files. When preparing a NanoPi backup machine, you should define which business capabilities will be restored, and then verify that the corresponding system version, package, and configuration are available.
translation_key: nanopi-friendlywrt-restore-cold-spare
slug: nanopi-friendlywrt-restore-cold-spare
lang: en
date: '2026-12-03'
author: ArmSoM
category: connectivity
products:
- Sige5
tags:
- FriendlyELEC
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

When preparing a NanoPi backup machine, you should define which business capabilities will be restored, and then verify that the corresponding system version, package, and configuration are available.

## Inventory from three types of materials

The first category is a bootable image of the exact form factor, the second category is the installation package and configuration, and the third category is controlled storage of credentials and device identity. Find out what files are actually included in the backup tool and verify that the corresponding packages are available in the recovery environment. Different board types or major versions should be verified separately.

## Practice at offline work stations

Use the backup machine and isolation switch to complete the recovery, and access a test client according to the physical port diagram. Verify address acquisition, resolution, routing and business services in sequence. Not only must the private certificate exist, but the validity period and device time must also be confirmed to be correct.

## Measuring the true recovery window

Timing starts from getting the blank standby machine until the business client completes the first successful request. Record the most time-consuming steps, the wire required, and who must provide the information. When the recovery time exceeds the allowed downtime window, you can provision mirroring or prepare a verified standby machine in advance.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [OpenWrt backup and recovery](https://openwrt.org/docs/guide-user/troubleshooting/backup_restore)
- [FriendlyWrt construction and release of FriendlyELEC](https://github.com/friendlyarm/Actions-FriendlyWrt)
- [OpenWrt sysupgrade and backup implementation](https://github.com/openwrt/openwrt/blob/main/package/base-files/files/sbin/sysupgrade)

## Related questions

- [Moving FriendlyWrt settings from NanoPi to a new gateway](/articles/friendlywrt-cross-device-config-migration/)
- [Tracking Radxa and ArmSoM system images by source, checksum and board revision](/articles/radxa-download-image-provenance/)
