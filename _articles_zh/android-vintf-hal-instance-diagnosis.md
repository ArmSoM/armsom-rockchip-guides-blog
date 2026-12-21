---
title: Android BSP 移植时报 VINTF 不匹配，先核对哪个 HAL 实例？
description: 从第一条不匹配记录定位 framework 要求的接口与设备清单声明的实例，缩小联调范围。
excerpt: 从第一条不匹配记录定位 framework 要求的接口与设备清单声明的实例，缩小联调范围。
translation_key: android-vintf-hal-instance-diagnosis
slug: android-vintf-hal-instance-diagnosis
lang: zh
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
social_image_alt: Android framework 兼容矩阵中的实例要求与设备清单提供的实例之间的匹配
---

## 从错误里取出完整名字

保留失败镜像的 system、vendor、odm 构建标识和第一条未满足要求。抄下接口包、版本、接口名和实例名。两行都含有 camera 或 audio，仍可能指向不同实例。不要把 VINTF 文件自身的格式版本当作 HAL 版本。

## 从要求端走到提供端

framework 兼容矩阵说明系统要求设备提供什么；设备 manifest 汇总 vendor、ODM 和适用片段的声明。用产品实际目标 FCM 级别及 SKU 比对最终组装的文件。例如在要求特定实例 default 时，只声明另一个名为 external 的实例，不能仅凭接口名相同就算匹配。

```bash
adb shell getprop ro.build.fingerprint
adb shell getprop ro.vendor.build.fingerprint
adb shell getprop ro.boot.product.hardware.sku
adb shell ls /vendor/etc/vintf
adb shell ls /odm/etc/vintf
adb shell ls /system/etc/vintf
```

![Android framework 兼容矩阵中的实例要求与设备清单提供的实例之间的匹配](/assets/engineering-notes-c-20261208/android-vintf-hal-instance-diagnosis-en.webp)

## 静态检查通过后还要看什么？

先核对这组 system/vendor 产物是否确属同一组受支持组合，再用该 Android 分支的 VINTF 检查工具验证。即便清单匹配，服务也可能未启动。接着查实现是否打包、启动日志和客户端实际请求的实例，分别记录声明、注册和可调用状态。

交接时附上矩阵中要求的接口、合并后清单的对应条目，以及运行时查到的服务名。三项能相互对照，接手的人就能判断需要改产品声明、补服务启动，还是修正客户端请求。

## 技术依据与延伸阅读

- [AOSP · VINTF](https://source.android.com/docs/core/architecture/vintf)
- [AOSP · Manifests](https://source.android.com/docs/core/architecture/vintf/objects)
- [AOSP · Matching rules](https://source.android.com/docs/core/architecture/vintf/match-rules)
- [Rockchip Android SDK 怎么选：完整 SDK、SSI 与 GRF 的工程区别](/zh/articles/rockchip-android-sdk-ssi-grf-selection/)
