---
title: "SDDiskTool reports success. How do you verify the Rockchip board actually upgraded?"
description: "Qualify an SD upgrade card by recording its purpose, the old and new build IDs, the target storage and the first cold boot without the card."
excerpt: "Qualify an SD upgrade card by recording its purpose, the old and new build IDs, the target storage and the first cold boot without the card."
translation_key: "sddisktool-upgrade-card-handoff"
slug: "sddisktool-upgrade-card-handoff"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "linux"
products: []
tags: ["SDDiskTool", "Rockchip", "firmware", "factory testing"]
image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image: "/assets/guides-20261208/sd-upgrade-en.webp"
social_image_alt: "SD upgrade card preparation and card-free build verification"
---

A successful SDDiskTool run answers a question about the card writer. The customer has a different question: after removing the card and cycling power, does the board run the agreed release? Define that test before shipping cards, particularly if inserting one can overwrite onboard storage.

![SD upgrade card preparation and card-free build verification](/assets/guides-20261208/sd-upgrade-en.webp)

## Label each card by its intended behavior

| Tool mode | Expected use | Evidence to retain |
| --- | --- | --- |
| SD Boot | Start a compatible system from the card | Card image ID and expected behavior after removal |
| Upgrade Firmware | Run a product-specific update onto target storage | Old/new builds, completion signal and result without the card |
| PCBA Test | Start the matching factory test environment | Fixture version, tests performed and results |

Check the target board and BSP guide for support. Retain the tool version, full firmware filename and author-provided checksum. If every delivery is called `update.img`, compare the published value with `Get-FileHash -Algorithm SHA256 .\update.img` on your Windows host. [ArmSoM SDDiskTool directory](https://github.com/ArmSoM/rockchip-tools/tree/main/downloads/sd-disk-tool) · [SDDiskTool modes](/articles/rockchip-tool-sd-disk-tool/)

## Choose a build identifier that will change

Use an expendable test board. Record its revision, current build, data that must survive and recovery procedure. On Android, `adb shell getprop ro.build.fingerprint` is useful when releases carry distinct fingerprints. On Linux, use the product's release ID or a known package version if both images have the same `/etc/os-release`. An unchanged splash screen tells you little about the running software.

## Record three moments

1. Before insertion, read the old ID, connect a serial console and back up any retained test data.
2. During upgrade, record the target medium and the board guide's completion signal. Maintain power until writing finishes.
3. Shut down as directed, remove the card, cold-boot, read the ID again and exercise a feature unique to the release. Check the settings specified for retention.

If the new version appears only with the card inserted, compare the chosen mode with the boot log and the destination actually written. If the first card-free boot fails, save that first log. Recreating the card immediately can lose the best clue about image layout or boot order.
