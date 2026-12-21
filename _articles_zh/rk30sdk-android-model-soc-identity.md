---
title: Android 显示 rockchip rk30sdk，怎么确认板上到底是哪颗 SoC？
description: 把产品名、Android 的 SoC 属性、设备树和实物板号放在一起核对，再寻找对应的硬件资料。
excerpt: 把产品名、Android 的 SoC 属性、设备树和实物板号放在一起核对，再寻找对应的硬件资料。
translation_key: rk30sdk-android-model-soc-identity
slug: rk30sdk-android-model-soc-identity
lang: zh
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
social_image_alt: 产品标签、设备树和板级 BOM 提供三类可交叉核实的身份信息
---

## 先保留原始身份信息

“关于设备”中的型号可以来自产品构建配置。看到 rk30sdk 时，先记录产品型号、板级平台、系统指纹和板上丝印。支持相应 Android 版本的设备可能还提供 ro.soc.model；老镜像或厂商未填写时，输出可以为空。空值本身不能识别芯片。

## 读取正在运行的设备树

Linux 设备树的 compatible 是以零字节分隔的一串名称，通常从具体板型到较通用的兼容项。示例在可读的调试系统上逐行显示这些字符串。设备树说明这份固件声称支持什么；错刷或移植中的镜像也可能带错设备树。

```bash
adb shell getprop ro.product.model
adb shell getprop ro.board.platform
adb shell getprop ro.soc.model
adb shell getprop ro.build.fingerprint
adb exec-out cat /sys/firmware/devicetree/base/compatible | tr '\000' '\n'
```

![产品标签、设备树和板级 BOM 提供三类可交叉核实的身份信息](/assets/engineering-notes-c-20261208/rk30sdk-android-model-soc-identity-en.webp)

## 什么时候可以匹配资料？

从板卡料号、PCB 修订和 BOM 找到相应原理图，再检查它与设备树和 SoC 属性是否一致。将结果分别记为产品标签、软件所报平台和实物确认型号。若三者冲突，保留冲突项，先查板级支持资料，再决定该使用哪份手册。

如果两台板都显示 rk30sdk，但 PCB 修订不同，就为它们分别建档。系统属性和设备树可能来自同一固件包；两者相同，也值得按各板的实装料号核实一次。

## 技术依据与延伸阅读

- [Android · Build.MODEL / SOC_MODEL](https://developer.android.com/reference/android/os/Build)
- [Linux · Devicetree usage model](https://docs.kernel.org/devicetree/usage-model.html)
- [Rockchip Android Recovery 完整开发指南](/zh/articles/248-rockchip-android-recovery/)
