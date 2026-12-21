---
title: Android reports rockchip rk30sdk. Which SoC is actually on the board?
description: Cross-check the product label against Android properties, the running device tree and the board revision.
excerpt: Cross-check the product label against Android properties, the running device tree and the board revision.
translation_key: rk30sdk-android-model-soc-identity
slug: rk30sdk-android-model-soc-identity
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- rk30sdk
- Device Tree
image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image: /assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp
social_image_alt: Product label, running device tree and assembly BOM provide different evidence of identity
---

## Keep the unmodified identifiers

The model shown in About can come from product build configuration. When it reads rk30sdk, record the model, board platform, build fingerprint and PCB markings. Newer Android releases may also populate ro.soc.model. An empty field on an older or vendor-specific image does not identify the silicon.

## Read the running device tree

The root compatible property is a list of NUL-separated strings, usually ordered from a specific board to broader compatibles. The example displays one per line on a debug image that allows access. The tree describes the hardware expected by that firmware; a port under development can carry the wrong tree.

```bash
adb shell getprop ro.product.model
adb shell getprop ro.board.platform
adb shell getprop ro.soc.model
adb shell getprop ro.build.fingerprint
adb exec-out cat /sys/firmware/devicetree/base/compatible | tr '\000' '\n'
```

![Product label, running device tree and assembly BOM provide different evidence of identity](/assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp)

## Match the hardware records

Use the assembly identifier, PCB revision and BOM to find the corresponding schematic. Compare it with the device tree and SoC property. Keep distinct entries for the product label, software-reported platform and confirmed fitted part. Investigate disagreements before selecting a hardware manual or image.

If two boards report rk30sdk but have different PCB revisions, keep separate records. System properties and the device tree can come from the same firmware package. Matching strings still warrant a check against the fitted part on each board.

## Sources and related reading

- [Android · Build.MODEL / SOC_MODEL](https://developer.android.com/reference/android/os/Build)
- [Linux · Devicetree usage model](https://docs.kernel.org/devicetree/usage-model.html)
- [Rockchip Android Recovery Developer Guide](/articles/248-rockchip-android-recovery/)
