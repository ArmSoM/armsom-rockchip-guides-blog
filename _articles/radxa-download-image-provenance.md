---
title: Tracking Radxa and ArmSoM system images by source, checksum and board revision
description: The scene says "the Debian image used last time", which usually lacks enough information to reproduce.
excerpt: The scene says "the Debian image used last time", which usually lacks enough information to reproduce. Whether using Radxa official download or ArmSoM release image, the file, source, board type and subsequent changes should be recorded. File names and dates are only suitable for assisted search.
translation_key: radxa-download-image-provenance
slug: radxa-download-image-provenance
lang: en
date: '2026-12-03'
author: ArmSoM
category: production
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Whether using Radxa official download or ArmSoM release image, the file, source, board type and subsequent changes should be recorded. File names and dates are only suitable for assisted search.

## Keep two levels of abstracts

First save the download page, release version and verification information provided by the manufacturer, and then record the SHA-256 of the actual archive file. The compressed package and the decompressed image are two objects. It is necessary to indicate which one is counted. Self-calculated summaries can identify subsequent changes, and the credibility of the source still depends on evidence such as the publishing channel.

## Write the difference as an incremental record

The original image, application installation package, board-level overlay and field parameters are numbered separately. If the trial production personnel manually adjust the fan strategy in the system, write down the change content and corresponding acceptance. Only one modified copy of the entire file exists, making it difficult to explain why the next version behaves differently.

## Practice a repair

Only give the maintenance colleagues the equipment number and this version table, let them find the original system and required configuration, restore it on the spare board and complete the business self-test. Being able to reconstruct a terminal from records is more convincing than a "completely filled out" form.

## Generate local summary for the image in hand

~~~sh
sha256sum ./board-image.img
~~~

Replace board-image.img with the actual file name and indicate whether it is a compressed package or an unzipped image.

## Board documentation and references

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · hardware and interface manual](https://docs.armsom.org/armsom-cm5) · [CM5 · product page](https://www.armsom.org/cm5)
- [Radxa ROCK 5B official download page](https://docs.radxa.com/en/rock5/rock5b/download)
- [ArmSoM CM5 Carrier-Board Design: From Raspberry Pi Prototype to Product](https://blog.armsom.org/articles/019-cm5-carrier-production/)

## Related questions

- [How to prove an Orange Pi eMMC backup can be restored](/articles/orange-pi-emmc-backup-restorability/)
- [Cloning a Raspberry Pi project onto ArmSoM boards without duplicating device identities](/articles/pi-golden-image-device-identity/)
