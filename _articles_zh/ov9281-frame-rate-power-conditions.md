---
title: OV9281 的 120 fps 和 156 mW 能放进同一张规格表吗？
description: 按分辨率、输出格式和供电测量点解读 OV9281 的公开指标，为 Rockchip 相机板编写可复核的测试条件。
excerpt: 按分辨率、输出格式和供电测量点解读 OV9281 的公开指标，为 Rockchip 相机板编写可复核的测试条件。
translation_key: ov9281-frame-rate-power-conditions
slug: ov9281-frame-rate-power-conditions
lang: zh
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- OV9281
- CSI-2
- RAW10
image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp
social_image: /assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions-share.webp
social_image_alt: OV9281 全分辨率 RAW10 在两条数据通道上传输的有效载荷计算
---

相机选型表常把两个数字并排写。OV9281 的产品简介列出全分辨率最高帧率和工作功耗，却没有给出每一种接口、位深、曝光与温度组合的功耗曲线。工程上要把这两个指标分别验收。

## 先算接收端要搬多少数据

1280×800 在 120 fps、RAW10 下每秒产生 1.2288 Gbit 有效像素数据。平均到两条 CSI-2 数据通道是每条 614.4 Mbit/s，协议开销尚未计入。并行 DVP 要按其位宽、像素时钟和消隐重新核算；不能把 CSI-2 的每通道速率填入 DVP 表。

```text
1280 × 800 × 120 × 10 = 1,228,800,000 bit/s
1,228,800,000 ÷ 2 = 614,400,000 bit/s
1,000 ms ÷ 120 ≈ 8.33 ms
```

![OV9281 全分辨率 RAW10 在两条数据通道上传输的有效载荷计算](/assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp)

## 测帧率要保存什么？

先固定模式、位深、曝光与输入时钟，记录接收端实际协商的格式。120 fps 的帧周期约为 8.33 ms。连续保存一段时间的帧序号和时间戳，检查跳号与间隔；单看预览窗口刷新率会把显示链路的限制带进结果。

举例，10 秒采到 1,200 帧只说明平均值接近 120 fps。若中间出现约 16.7 ms 的间隔，再出现很短的间隔，应保留原始时间戳并检查采集队列，不能只报告平均值。

## 156 mW 在哪里测？

厂商给出工作功耗 156 mW 和待机电流 150 µA。传感器有模拟、核心和 I/O 电源轨；要和芯片指标比较，应分别测各轨电压与电流，再将各轨功率相加。板卡输入还包含稳压损耗及其他器件，应单列记录。报告中注明接口、模式、曝光、温度和测点。

## 技术资料与延伸阅读

- [OMNIVISION · OV9281](https://www.ovt.com/products/ov9281/)
- [OV9281 Product Brief v1.4 (PDF)](https://www.ovt.com/wp-content/uploads/2024/05/OV9281-PB-v1.4-WEB.pdf)
- [Rockchip VI 驱动完整指南：ISP、VICAP、传感器与摄像头调试](/zh/articles/074-rockchip-vi-driver/)
