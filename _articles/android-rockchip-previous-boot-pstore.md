---
title: Find the previous kernel panic after a Rockchip Android reboot
description: Preserve pstore records separately from the new boot log when investigating an intermittent restart.
excerpt: Preserve pstore records separately from the new boot log when investigating an intermittent restart.
translation_key: android-rockchip-previous-boot-pstore
slug: android-rockchip-previous-boot-pstore
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- ramoops
- pstore
image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image: /assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp
social_image_alt: A preserved crash record and the next kernel log belong to separate boot timelines
---

## Collect before interpreting

On an authorized debug device, look in /sys/fs/pstore early after restart. A configured ramoops backend may expose dmesg-ramoops-N and console records. Copy accessible files with their names, build fingerprint and collection time. The suffix N identifies a record slot and cannot establish the boot number.

## Reconstruct the two boots

Current dmesg normally starts with the running kernel. Take the first anomaly, stack trace and final lines from the saved record and compare them with the reboot reason and serial log. The last driver to print need not have caused the crash. Treat boot-relative timestamps as sequences within their respective boots.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.boot.bootreason
adb shell ls -la /sys/fs/pstore
adb pull /sys/fs/pstore ./pstore-capture
```

![A preserved crash record and the next kernel log belong to separate boot timelines](/assets/engineering-notes-c-20261208/android-rockchip-previous-boot-pstore-en.webp)

## Interpret an empty directory

Check kernel options, reserved memory, collection services and read access. A hard power loss may erase RAM. If no record survives, report that evidence gap and retain any external console capture. A clean log from the next boot does not explain the previous reset.

If only a console record survives, mark the last complete message and the point where output stops. Power loss or a watchdog reset can also leave an abruptly truncated log. Keep those possibilities open while comparing reset evidence.

## Sources and related reading

- [Linux · Ramoops oops/panic logger](https://docs.kernel.org/admin-guide/ramoops.html)
- [Rockchip Android Log System: Exceptions, Kernel Panic and Log Management](/articles/258-rockchip-android-log-system/)
