---
title: "RK3568 的 H.265 硬编码上限是多少？用 600 帧验证 1080p60"
description: "Rockchip 公布的 H.265 编码规格为 1080p60。用可复查的 GStreamer 管线、输出文件和计时方法，在 Sige3 或你的 RK3568 镜像上验证。"
excerpt: "Rockchip 公布的 H.265 编码规格为 1080p60。用可复查的 GStreamer 管线、输出文件和计时方法，在 Sige3 或你的 RK3568 镜像上验证。"
translation_key: "rk3568-hevc-encoder-verification"
slug: "rk3568-hevc-encoder-verification"
lang: "zh"
date: "2026-12-08"
author: "ArmSoM"
category: "media"
products: ["Sige3"]
tags: ["RK3568", "H.265", "GStreamer", "MPP"]
image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image: "/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp"
social_image_alt: "RK3568 原厂功能框图，包含视频处理单元"
---

**Rockchip 给 RK3568 的 H.265 硬编码规格是 1920 × 1080、60 帧/秒。** 同一产品页还列有 4K60，那一栏对应解码。选录像板时要看编码栏；验证某个板卡镜像能否持续录制，还要看相机、编码器和存储能否一起跟上。下面给出一套可复测的方法，文中没有把芯片规格写成 Sige3 的实测成绩。[Rockchip RK3568 产品规格](https://www.rock-chips.com/a/en/products/RK35_Series/2021/0113/1276.html)

![RK3568 原厂功能框图，包含视频处理单元](/assets/datasheet-series-20261110/rk3568-datasheet-p19.webp)

## 先单测编码链，再接相机

在有 Rockchip MPP 插件的 Linux 镜像上，先执行 `gst-inspect-1.0 mpph265enc`。记录插件路径、版本和输入格式。若返回找不到元素，先核对镜像提供的硬件编码接口和软件包。直接换成软件编码器，会改变这次测试的对象。[Rockchip MPP](https://github.com/rockchip-linux/mpp)

在有写权限、空间充足的目录中运行下面的示例。`is-live=true` 让测试源按实时节奏送入 600 帧。理想输入时长约 10 秒。每次使用新的输出文件名，避免覆盖旧样本。

```bash
time gst-launch-1.0 -e videotestsrc is-live=true num-buffers=600 \
  ! 'video/x-raw,format=NV12,width=1920,height=1080,framerate=60/1' \
  ! mpph265enc ! h265parse ! mp4mux ! filesink location=test-1080p60.mp4
ffprobe -v error -select_streams v:0 -count_frames \
  -show_entries stream=codec_name,width,height,avg_frame_rate,nb_read_frames,duration \
  -of default=noprint_wrappers=1 test-1080p60.mp4
```

看输出是否为 `hevc`、1920×1080，以及实际解码计数是否为 600。再看流时长和命令耗时。文件标记 60 fps、程序却花了远多于 10 秒才结束，是继续排查实时能力的理由。合成测试源本身也消耗 CPU，所以要记录 CPU 占用和管线告警。

## 加上真实输入后，怎样算通过？

先将测试源换成板卡上已经验证的相机采集路径，对照相机实际协商的帧率与像素格式。接着写入产品真正使用的 SD 卡、eMMC 或 SSD，运行到板温稳定。分别记录输入帧数、输出帧数、测试时长和存储错误。若必须同时预览或推理，最后再把这两项加回去，重复同一组计数。这样即使丢帧，也知道该回查采集、格式转换还是落盘环节。[Sige3 板卡文档](https://docs.armsom.org/armsom-sige3) · [RK3568 数据手册解读](/zh/articles/rk3568-datasheet-v12/)
