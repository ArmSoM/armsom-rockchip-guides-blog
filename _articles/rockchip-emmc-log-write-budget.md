---
title: Estimating daily eMMC log writes on a Rockchip terminal
description: After choosing an eMMC with sufficient capacity, you still need to understand the continuous writing workload.
excerpt: After choosing an eMMC with sufficient capacity, you still need to understand the continuous writing workload. Logs, database transactions, temporary files, and upload caches can all be primary write sources. First, sample the target board according to typical shifts, and then compare it with the endurance information of the specific memory device.
translation_key: rockchip-emmc-log-write-budget
slug: rockchip-emmc-log-write-budget
lang: en
date: '2026-12-03'
author: ArmSoM
category: storage
products:
- CM5
tags:
- Rockchip
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Logs, database transactions, temporary files, and upload caches can all be primary write sources. First, sample the target board according to typical shifts, and then compare it with the endurance information of the specific memory device.

## First find the daily business writing volume

If 4 KB of logs are appended every second, this alone will write approximately 346 MB per day, calculated in decimal units. Log compression and rotation affect reserved space, and file system metadata and internal write amplification affect actual writes to the media. Business bytes are only a starting point for budgeting.

## Design two groups of meaningful samples

Observe the directory growth and block device write count during normal networking and server disconnection respectively. Fix the sampling length and record the device restart time. If the service is disconnected and complete errors will be printed repeatedly, frequency limiting or sampling first is often more effective than simply shortening the retention period.

## Also retain diagnostic capabilities

Preserve startup exceptions, key configuration changes and the latest fault context. High-frequency debug tracing is enabled on demand. Verify that the business continues to run when logs are full and rotated, and then use daily reports to adjust partitioning and spare parts strategies.

## Board documentation and references

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · hardware and interface manual](https://docs.armsom.org/armsom-cm5) · [CM5 · product page](https://www.armsom.org/cm5)
- [ArmSoM CM5 Carrier-Board Design: From Raspberry Pi Prototype to Product](https://blog.armsom.org/articles/019-cm5-carrier-production/)
- [systemd unit dependency and startup sequence](https://www.freedesktop.org/software/systemd/man/latest/systemd.unit.html)

## Related questions

- [Keeping an Orange Pi serial dashboard from duplicating samples after a network outage](/articles/orange-pi-serial-dashboard-offline-cache/)
- [Why a NanoPi NAS can fill its system disk when a USB drive is missing](/articles/nanopi-usb-nas-missing-mount/)
