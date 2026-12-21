---
title: Rockchip NV12 图右边花屏、底部发绿，先查 stride 和 UV 起点
description: 一张图的可见宽度不一定等于内存中相邻两行的距离。
excerpt: 一张图的可见宽度不一定等于内存中相邻两行的距离。把对齐过的 Rockchip 视频缓冲当作连续的紧密图片读取，会导致右侧错位或颜色平面偏移。先从生产缓冲的接口获取布局，而非仅从画面大小推导。
translation_key: rockchip-nv12-row-stride-green-frame
slug: rockchip-nv12-row-stride-green-frame
lang: zh
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

把对齐过的 Rockchip 视频缓冲当作连续的紧密图片读取，会导致右侧错位或颜色平面偏移。先从生产缓冲的接口获取布局，而非仅从画面大小推导。

## 用一组数字看错位

若画面宽 1920 像素、8 位亮度平面每行实际占 2048 字节，则下一行 Y 从前一行之后 2048 字节开始。按 1920 递增，每行会多错 128 字节。UV 起点还取决于实际分配高度、平面偏移和缓冲组织。

## 制作一份紧密布局的对照图

只对确认是线性布局的输入，按实际 stride 逐行复制可见 Y，再依照描述符复制 UV。分别核对 NV12 与 NV21 的两种色度顺序。压缩或有修饰符的表面应走支持其格式的转换路径。

## 用哪张图判断分歧

保存原描述符、转换后的紧密图和屏幕显示结果。紧密图已正确而显示异常，范围多半在后续显示或导入环节。紧密图也异常，则回到生产者格式和缓冲偏移检查。

## 线性 NV12 读图时保存的字段

| 字段 | 决定什么 |
| --- | --- |
| 可见宽高 | 输出图片显示范围 |
| Y 与 UV 的行步长 | 每次移动到下一行多少字节 |
| 平面起点或偏移 | 从哪里读色度数据 |
| 内存布局标识 | 能否直接用 CPU 按行读取 |

## 板卡与技术资料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 硬件与接口手册](https://docs.armsom.org/zh/armsom-sige7) · [Sige7 产品页](https://www.armsom.org/sige7)
- [Rockchip MPP 及编解码示例](https://github.com/rockchip-linux/mpp)
- [Rockchip librga 接口与约束](https://github.com/airockchip/librga)

## 相关问题

- [Rockchip RGA 裁剪 NV12 局部画面，奇数坐标应怎样处理？](/zh/articles/rockchip-rga-crop-roi-alignment/)
- [Rockchip 零拷贝管线偶尔串帧，DMA-BUF 何时可以归还？](/zh/articles/rockchip-dmabuf-buffer-lifetime/)
