---
title: "Moving an Android APK to 64-bit-only RK3668: find the native code first"
description: "Audit JNI libraries, ABI splits and bundled executables before moving an Android application to the RK3668 platform described in Rockchip REL02."
excerpt: "Audit JNI libraries, ABI splits and bundled executables before moving an Android application to the RK3668 platform described in Rockchip REL02."
translation_key: "rk3668-64-bit-apk-audit"
slug: "rk3668-64-bit-apk-audit"
lang: "en"
date: "2026-12-08"
author: "ArmSoM"
category: "android"
products: []
tags: ["RK3668", "Android", "APK", "arm64-v8a"]
image: "/assets/rk3668-rel02/en/page-4.webp"
social_image: "/assets/rk3668-rel02/en/page-4.webp"
social_image_alt: "CPU architecture and application support in RK3668 REL02"
---

If your Android application calls a closed-source camera SDK, ask its supplier for the `arm64-v8a` build early. Rockchip's RK3668 Application REL02 describes a 64-bit-only platform. Rebuilding a Java or Kotlin screen will not convert a bundled 32-bit library or helper executable. [Rockchip RK3668 Application REL02](https://blog.armsom.org/downloads/rk3668/RK3668-SoC-Application-REL02-20261009.pdf)

![CPU architecture and application support in RK3668 REL02](/assets/rk3668-rel02/en/page-4.webp)

## Inspect the package that ships

On a development machine with `unzip`, list native libraries in your release APK.

```bash
unzip -Z1 app-release.apk | grep -E '^lib/[^/]+/[^/]+\.so$' | sort
```

Compare `lib/armeabi-v7a/` and `lib/arm64-v8a/` library by library. If your own JNI wrapper has both builds but the camera vendor ships only the former, track the vendor library as a separate migration dependency. An empty listing calls for a look at delivery format: an App Bundle can deliver ABI-specific split APKs beside the base package. Also inventory executables extracted from assets or supplied in the product image. [Android's 64-bit migration guide](https://developer.android.com/google/play/requirements/64-bit)

## Check the objects and their dependencies

In an extracted package, run `readelf -h lib/arm64-v8a/libcamera.so`, substituting a real library name. Check for `ELF64` and `AArch64`. Use `readelf -d` to list `NEEDED` shared libraries. Track private dependencies separately from platform libraries because their packaging and visibility differ. A valid 64-bit wrapper still cannot load a missing dependency.

## Exercise the code path that loads the SDK

Keep one row per feature with the library, supplier version, available ABI and acceptance action. For a barcode reader, open the camera and decode a known label; successfully launching the home screen may never load the scanner SDK. A 64-bit-only Android test environment can uncover packaging faults now. Retest HAL, camera and acceleration interactions on the actual RK3668 BSP and hardware when available. Record the device and build used for each result. [ArmSoM RK3668 platform guide](/articles/rk3668-application-guide-rel02/)
