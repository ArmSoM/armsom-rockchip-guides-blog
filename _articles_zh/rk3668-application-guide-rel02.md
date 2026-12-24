---
title: "从 RK3588 迁移到 RK3668，Linux 项目先测什么？"
description: "先在现有开发板上检查交付的二进制文件，记录摄像头负载，留下一组拿到 RK3668 样机后可以复测的基准数据。"
excerpt: "先在现有开发板上检查交付的二进制文件，记录摄像头负载，留下一组拿到 RK3668 样机后可以复测的基准数据。"
translation_key: "rk3668-application-guide-rel02"
slug: "rk3668-application-guide-rel02"
lang: "zh"
date: "2026-11-06"
last_modified_at: "2026-12-24"
author: "ArmSoM"
category: "ai"
products: ["Sige7"]
tags: ["RK3588","RK3668","Linux","AArch64","MIPI CSI"]
image: "/assets/rk3668-linux/stages-zh.svg"
social_image: "/assets/rk3668-linux/stages-zh.png"
social_image_alt: "三组摄像头测试"
---

预览时相机能稳定输出每秒 30 帧，一点录像就开始丢帧。假如换板时连内核和编码器也一起换了，排查就得从头开始。更省时间的办法，是先在 RK3588 上保留一套能稳定复现的负载。

下文以运行 Linux 的 ArmSoM Sige7 为例。记录表中的 RK3668 一栏留空，等拿到样机再按同样条件填写。文中的数字是测试条件示例，尚无 Sige8 实测数据。

## 1. 先查应用程序，再查动态库

在安装了 GNU Binutils 的 Linux 开发机上进入交付目录。把示例路径换成自己的程序和相机动态库。这些命令只读文件，不会启动应用。

```bash
export LC_ALL=C
readelf -h ./bin/vision | grep -E "Class:|Machine:"
readelf -h ./lib/libcamera_vendor.so | grep -E "Class:|Machine:"
readelf -d ./bin/vision | grep NEEDED
```

原生 64 位 Arm 文件应同时显示 **ELF64** 和 **AArch64**。即使主程序正确，ELF32 的相机插件也无法装入 ELF64 进程。应先向供应商索取 arm64 版本，或自行重新编译。对 NEEDED 列出的依赖和运行时加载的插件也要逐个检查。

文件头相符只是第一步。还要随测试结果保存系统镜像版本、内核、C 库、NPU 运行库和驱动版本。

## 2. 每次只增加一项负载

例如，把同一颗传感器固定在 1920 × 1080、30 fps。先预热 5 分钟，每组运行 10 分钟，重复 3 次。场景、模型、输入尺寸、散热和电源保持一致，录像时使用同一块 SSD 和相同编码参数。

![三组摄像头测试](/assets/rk3668-linux/stages-zh.svg)

| 组别 | 开启的功能 | 重点记录 |
|:--|:--|:--|
| A | 采集 | 帧序号缺口和实际帧率 |
| B | A + 推理 | 输入队列深度、推理时间与 p95 延迟 |
| C | B + 录像 | 写入停顿、丢帧数与峰值温度 |

用同一个单调时钟记录帧到达应用和检测结果返回的时刻，按帧 ID 配对。p95 表示已完成帧中有 95% 的耗时不超过这个值。丢掉的帧单独计数，避免因为跳过慢帧让结果显得更快。

## 3. 从第一组出现异常的测试开始排查

A 组就丢帧，先查传感器模式、驱动和采集缓冲区。B、C 两组都变慢，分开测缩放、色彩转换和推理。只有 C 组卡顿，就把编码队列深度与写盘时间对齐。先关录像重跑 B 组，再判断是不是 SSD 的问题。

## 4. 拿到样机后怎么复测

拿到 RK3668 样机后，先用一路相机复测，再加第二路。模型转换后要用固定图片集对照原模型输出。先定好精度、延迟和丢帧的验收标准，再比较两块板的数据。相机或驱动有变化，也要写在结果旁边。

**[下载 RK3588 与 RK3668 测试记录空表（CSV）](/assets/rk3668-linux/rk3588-rk3668-zh.csv)**

## 板卡与参考资料

- [瑞芯微 RK3668 规格和样片计划](https://www.armsom.org/zh/post/rk3668-application-guide-44-tops-npu-all-9-slides-and-pdf-download)
- [查看 ArmSoM Sige8 RK3668 开发板规划和接口布局](https://www.armsom.org/zh/armsom-sige8)
- [ArmSoM Sige7 软硬件文档](https://docs.armsom.org/zh/armsom-sige7)
- [GNU Binutils · readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)
