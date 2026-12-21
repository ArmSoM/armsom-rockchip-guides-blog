---
title: Why an ARM64 Linux .so for Rockchip cannot simply be packaged in an Android APK
description: The same CPU instruction set is only a condition for binary compatibility.
excerpt: The same CPU instruction set is only a condition for binary compatibility. Android's C libraries, dynamic linkers, NDK API levels, and APK packaging rules differ from desktop Linux distributions. When doing cross-end integration for RKNN or other native libraries, you must choose the official target build respectively.
translation_key: rockchip-android-linux-aarch64-so
slug: rockchip-android-linux-aarch64-so
lang: en
date: '2026-12-03'
author: ArmSoM
category: android
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Android's C libraries, dynamic linkers, NDK API levels, and APK packaging rules differ from desktop Linux distributions. When doing cross-end integration for RKNN or other native libraries, you must choose the official target build respectively.

## Read the dependencies of the library first

Use readelf -h and readelf -d on the development machine to check the machine type and required shared libraries. If a library for glibc is mixed into the Android build, changing the file name will not change the dependency. Check the ABI directory and the actual number of process bits in the APK, and confirm that the dependent libraries are complete.

## Do a smaller experiment than the full application

First let the minimal JNI method load the target library and return the version, then add a fixed input to perform an inference. When the library can be loaded but the device cannot be opened, the next step is to check the devices exposed by the target image and the allowed calling paths. There is no need to repeatedly change the APK file name.

## Fixed two sets of delivery catalogs

Group Linux and Android header files, runtime libraries, examples, and licensing information by target. Recording the required system version, application ABI and target image allows the integrator to determine which set of files should be obtained from the directory.

## Check the native libraries that need to be transplanted on the development machine

~~~sh
readelf -h ./libexample.so
readelf -d ./libexample.so
~~~

Replace ./libexample.so with the shared library to be checked.

## Board documentation and references

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · hardware and interface manual](https://docs.armsom.org/armsom-sige5) · [Sige5 · product page](https://www.armsom.org/sige5)
- [ABI supported by Android NDK](https://developer.android.com/ndk/guides/abis)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## Related questions

- [Which Python dependencies must be rebuilt when moving from Raspberry Pi to ArmSoM?](/articles/pi-python-venv-native-extensions/)
- [Shipping RKNN models with the right Rockchip runtime and system image](/articles/rockchip-rknn-host-runtime-manifest/)
