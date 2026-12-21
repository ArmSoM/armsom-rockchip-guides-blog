---
title: Rockchip Android 编译停在 hidl-gen，怎样从包名找到报错文件？
description: 遇到 “hidl-gen compilation failed check above errors”，先找到失败的那条命令。用它的 -r 参数和完整接口名，还原编译器实际查找的路径。
excerpt: 遇到 “hidl-gen compilation failed check above errors”，先找到失败的那条命令。用它的 -r 参数和完整接口名，还原编译器实际查找的路径。
translation_key: android-hidl-gen-package-root-build-error
slug: android-hidl-gen-package-root-build-error
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: android
products: []
tags:
- Android
- HIDL
- Rockchip
image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image: /assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp
social_image_alt: 从示例包根和版本推导出 ICapture.hal 的位置。
---

## 从失败任务向上读

在保留 HIDL 的 Rockchip Android 分支中，并行构建的最后几行可能属于别的任务。先定位 FAILED 对应的输出文件，再读同一条 `hidl-gen` 命令后的第一条诊断。保留包名、版本、行号和所有 -r 参数。

## 手算一次路径

假设接口名为 `vendor.demo.camera@1.0::ICapture`，命令里有 `-r vendor.demo:vendor/demo/interfaces`。用右侧目录替换 `vendor.demo`，再拼上 camera、1.0 和 `ICapture.hal`。下面是教学用的包名，在源码根目录用实际路径检查声明与导入。

![从示例包根和版本推导出 ICapture.hal 的位置。](/assets/engineering-notes-e-20261214/android-hidl-gen-package-root-build-error-en.webp)

*从示例包根和版本推导出 ICapture.hal 的位置。*

```bash
grep -nE -C 3 'hidl-gen|ERROR:|FAILED:' build.log
grep -nE '^[[:space:]]*(package|import)[[:space:]]' \
  vendor/demo/interfaces/camera/1.0/ICapture.hal
```

## 区分找不到包与哈希不符

如果文件存在，比较 package 声明和目录大小写。若报错指向 import，就用被导入包自己的映射再走一遍。若提示已冻结接口的哈希变化，先比对发布分支中的接口文件和 `current.txt`，确认是否误混了两个版本。

例如目录存在 camera/1.1，诊断却一直指向 camera/1.0。检查是谁仍在导入 1.0，并对照该产品的源码清单。把 1.1 目录改名成 1.0 无法恢复旧接口的声明和契约。

**能直接把新哈希追加到 `current.txt` 吗？**

先查接口变更是否兼容。对已发布接口做不兼容修改时需要新版本。直接追加记录会掩盖错误的分支组合。

## 技术资料与延伸阅读

- [Rockchip Android GMS 配置、认证测试与常见问题完整指南](/zh/articles/265-rockchip-android-gms-configuration/)
- [AOSP · Interfaces and packages](https://source.android.com/docs/core/architecture/hidl/interfaces)
- [AOSP · Interface hashing](https://source.android.com/docs/core/architecture/hidl/hashing)
