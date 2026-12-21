---
title: "RK3668 只跑 64 位程序，旧 Android APK 要提前检查哪些文件？"
description: "用 APK 文件列表和 readelf 识别 32 位 JNI、第三方 SDK 与外部 ELF，为 RK3668 应用迁移建立可验证的清单。"
excerpt: "用 APK 文件列表和 readelf 识别 32 位 JNI、第三方 SDK 与外部 ELF，为 RK3668 应用迁移建立可验证的清单。"
translation_key: "rk3668-64-bit-apk-audit"
slug: "rk3668-64-bit-apk-audit"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "android"
products: []
tags: ["RK3668", "Android", "APK", "arm64-v8a"]
image: "/assets/rk3668-rel02/en/page-4.webp"
social_image: "/assets/rk3668-rel02/en/page-4.webp"
social_image_alt: "RK3668 REL02 资料中的 CPU 架构与应用说明"
---

如果 Android 项目依赖多年前采购的相机 SDK，迁移 RK3668 时，最早应向供应商确认的是有没有 `arm64-v8a` 版原生库。Rockchip 的 RK3668 Application REL02 写明平台只支持 64 位程序。Java 或 Kotlin 界面能重新编译，藏在 SDK 里的 32 位 JNI 或命令行工具仍可能卡住整条业务流程。[RK3668 原厂 REL02 资料](https://blog.armsom.org/downloads/rk3668/RK3668-SoC-Application-REL02-20261009.pdf)

![RK3668 REL02 资料中的 CPU 架构与应用说明](/assets/rk3668-rel02/en/page-4.webp)

## 从真正交付的 APK 开始盘点

在有 `unzip` 的开发机上，针对发布构建执行下面的只读检查。请把文件名换成自己交付的包。

```bash
unzip -Z1 app-release.apk | grep -E '^lib/[^/]+/[^/]+\.so$' | sort
```

按库名横向比对 `lib/armeabi-v7a/` 与 `lib/arm64-v8a/`。例如自研库提供两份，而相机供应商只提供前者，就要单独跟进相机组件。若输出为空，先看应用是否采用拆分 APK。来自 App Bundle 的 ABI 专用分包可能独立于 `base.apk`；同时排查应用运行时解压的资源和设备镜像预装的可执行文件。[Android 官方 64 位迁移指南](https://developer.android.com/google/play/requirements/64-bit)

## 有 arm64 目录，还要检查里面有什么

在解包目录运行 `readelf -h lib/arm64-v8a/libcamera.so`，把示例库名换成实际文件。核对 ELF 类为 `ELF64`、架构为 `AArch64`；再用 `readelf -d` 查看 `NEEDED` 的动态依赖。一份 64 位封装库仍可能依赖没有随包交付的另一份库。由系统提供的依赖与应用私有依赖分别记录，方便在目标系统核对可见性和版本。

## 怎样验收闭源组件？

把每一项记成“功能 → 加载的库 → 供应商版本 → 64 位构建 → 验收动作”。例如扫码功能要实际打开相机并解出一张已知条码；只验证 APK 能安装或首页能打开，可能根本没有触发 JNI 加载。现阶段可先在仅支持 64 位的 Android 测试环境筛查打包问题，涉及相机 HAL、板卡驱动或加速库的项目留到对应 RK3668 BSP 和硬件上复测。REL02 中的工程样片时间属于规划，验收记录应注明所用设备。[RK3668 平台资料解读](/zh/articles/rk3668-application-guide-rel02/)
