---
title: 同是 ARM64，Rockchip Linux 的 .so 为什么不能直接放进 Android APK？
description: CPU 指令集相同只是二进制兼容的一项条件。
excerpt: CPU 指令集相同只是二进制兼容的一项条件。Android 的 C 库、动态链接器、NDK API 级别和 APK 打包规则，与桌面 Linux 发行版存在差异。给 RKNN 或其他原生库做跨端集成时，要分别选择官方提供的目标构建。
translation_key: rockchip-android-linux-aarch64-so
slug: rockchip-android-linux-aarch64-so
lang: zh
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

Android 的 C 库、动态链接器、NDK API 级别和 APK 打包规则，与桌面 Linux 发行版存在差异。给 RKNN 或其他原生库做跨端集成时，要分别选择官方提供的目标构建。

## 先读库的依赖

在开发机用 readelf -h 和 readelf -d 检查机器类型与所需共享库。若 Android 构建中混入面向 glibc 的库，修改文件名不会改变依赖。核对 APK 内的 ABI 目录与进程实际位数，并确认依赖库齐全。

## 做一个比完整应用更小的试验

先让最小 JNI 方法加载目标库并返回版本，再加入一份固定输入执行一次推理。能加载库而无法打开设备时，下一步查目标镜像公开的设备与允许的调用路径，无需反复改 APK 文件名。

## 固定两套交付目录

将 Linux 和 Android 的头文件、运行库、示例及许可信息按目标分组。记录所需系统版本、应用 ABI 与目标镜像，能让集成人员从目录就判断应取哪一套文件。

## 在开发机检查需要移植的原生库

~~~sh
readelf -h ./libexample.so
readelf -d ./libexample.so
~~~

将 ./libexample.so 换成待检查的共享库。

## 板卡与技术资料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige5) · [Sige5 产品页](https://www.armsom.org/sige5)
- [Android NDK 支持的 ABI](https://developer.android.com/ndk/guides/abis)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## 相关问题

- [树莓派 Python 程序迁移到 ArmSoM，哪些依赖必须重新安装？](/zh/articles/pi-python-venv-native-extensions/)
- [Rockchip RKNN 移交给现场时，怎样让模型、运行库和镜像对得上？](/zh/articles/rockchip-rknn-host-runtime-manifest/)
