---
title: Which HAL instance broke VINTF matching in an Android BSP port?
description: Trace the first missing requirement from the framework matrix to the assembled device manifest.
excerpt: Trace the first missing requirement from the framework matrix to the assembled device manifest.
translation_key: android-vintf-hal-instance-diagnosis
slug: android-vintf-hal-instance-diagnosis
lang: en
date: '2026-12-08'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- VINTF
- HAL
image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image: /assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp
social_image_alt: An instance requirement in the framework matrix compared with a device manifest declaration
---

## Copy the complete identity

Keep the system, vendor and ODM build identifiers with the first unsatisfied requirement. Copy the package, version, interface and instance. Two lines containing camera or audio can refer to different services. The VINTF schema version is separate from the HAL version.

## Follow the contract

The framework compatibility matrix states device requirements. The device manifest combines applicable vendor, ODM and fragment declarations. Compare the assembled files for the actual SKU and target FCM level. When a literal default instance is required, declaring only external under the same interface does not satisfy that instance requirement.

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.boot.product.hardware.sku
adb shell ls /vendor/etc/vintf
adb shell ls /odm/etc/vintf
adb shell ls /system/etc/vintf
```

![An instance requirement in the framework matrix compared with a device manifest declaration](/assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp)

## Separate declaration from availability

Verify that the shipped system and vendor artifacts form a supported pair, then run the branch’s VINTF compatibility check. A matching manifest can still describe a service that fails to start. Check the packaged implementation, startup logs and the instance requested by the client before closing the issue.

Hand over the required matrix entry, the matching line from the assembled manifest and the service name seen at runtime. Together they show whether to correct a product declaration, investigate service startup or change the client's request.

## Sources and related reading

- [AOSP · VINTF](https://source.android.com/docs/core/architecture/vintf)
- [AOSP · Manifests](https://source.android.com/docs/core/architecture/vintf/objects)
- [AOSP · Matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules)
- [Choosing a Rockchip Android SDK: full SDKs, SSI and GRF explained](/articles/rockchip-android-sdk-ssi-grf-selection/)
