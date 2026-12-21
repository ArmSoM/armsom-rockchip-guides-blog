---
title: 给香橙派和 ArmSoM 采购同一款 CSI 相机，询价单要写哪些条件？
description: 供应商说“支持 MIPI”还不足以开采购单。
excerpt: 供应商说“支持 MIPI”还不足以开采购单。相机模组的可用性横跨传感器、镜头、排线、板端接口和驱动。希望一款模组覆盖 Orange Pi 与 ArmSoM，必须为每个平台列出独立组合，并为寄样设定可观察的结果。
translation_key: orange-pi-csi-sensor-purchase-list
slug: orange-pi-csi-sensor-purchase-list
lang: zh
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- 香橙派
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

相机模组的可用性横跨传感器、镜头、排线、板端接口和驱动。希望一款模组覆盖 Orange Pi 与 ArmSoM，必须为每个平台列出独立组合，并为寄样设定可观察的结果。

## 让供应商提供可核对的料号

索要传感器和模组料号、连接器针脚图、排线同面或异面、所需时钟和通道配置。若成像需要自动对焦或红外切换，再确认相应执行器与驱动。相同传感器的两家模组可能采用不同电源和镜头。

## 把“能用”拆成具体动作

要求在所选系统版本上识别器件、稳定输出指定分辨率和帧率、保留一张室内与一张弱光原图。对文档扫描用例，关注边缘清晰度。对移动目标，关注曝光时间和拖影。

## 样机通过后锁定组合

保存样品标签、驱动版本、镜头焦距和排线型号。批量交付前用同一张标定图抽检，若供应商变更镜头或板端连接器，应重新检查对应项目。

## 寄样单应包含哪些字段

| 项目 | 要填的内容 |
| --- | --- |
| 光学 | 模组与镜头料号及视场需求 |
| 电气 | 针脚图和两端触点方向 |
| 软件 | 板号、镜像和驱动 |
| 验收 | 分辨率、曝光环境和示例图 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Orange Pi 5 官方板级配置](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [使用 V4L2 与 GStreamer 构建可复现的摄像头管线](https://blog.armsom.org/zh/articles/005-v4l2-gstreamer-camera-pipeline/)

## 相关问题

- [树莓派相机在新板上没画面，怎样沿 Sige7 的媒体链路定位？](/zh/articles/pi-camera-to-rk-media-graph/)
- [Radxa DSI 排线触点朝哪边？跨开发板选 FPC 的核对方法](/zh/articles/radxa-display-fpc-cable-orientation/)
