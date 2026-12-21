---
title: 麦克风装进外壳后声音发闷？从 MEMS 声孔到密封垫逐层排查
description: 给 P2 Pro 配外接麦克风时，裸板录音清楚，合盖后却像隔了一层布。保留同一份录音配置，逐层装回结构件，往往比先改均衡器更容易定位问题。
excerpt: 给 P2 Pro 配外接麦克风时，裸板录音清楚，合盖后却像隔了一层布。保留同一份录音配置，逐层装回结构件，往往比先改均衡器更容易定位问题。
translation_key: mems-microphone-enclosure-port-gasket
slug: mems-microphone-enclosure-port-gasket
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- MEMS
- P2 Pro
- PCB
image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image_alt: 底部进音结构示意，重点检查通孔对齐和密封面。
---

## 做三次可重复的录音

把声源和麦克风固定在支架上，保持距离、方向和增益不变。能关闭的自动增益、降噪和波束处理暂时关闭。依次记录裸板、按设计装好上盖、重新定位密封垫并按相同扭矩合盖三组扫频。比较相同频段的电平差。

## 把声道画成剖面图

沿面板孔、硅胶垫、PCB 孔一直画到麦克风底部。窄入口后接大空腔可能产生共振。垫片偏移会挡住孔，密封圈内未封的过孔还可能把机内声引入前腔。复装后若峰谷位置改变，优先查漏隙与压缩量。

![底部进音结构示意，重点检查通孔对齐和密封面。](/assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp)

*底部进音结构示意，重点检查通孔对齐和密封面。*

## 用尺寸做一次试算

对底部进音 MEMS，资料用焊环内径 S 和麦克风声孔直径 M 估算 PCB 孔径 D。取 S 为 1.10 mm、M 为 0.35 mm，试算得到 0.80 mm。出图前按器件厂推荐焊盘、对位公差和加工毛刺复核，不能把示例值作为通用钻孔尺寸。

```text
D = (S − M) × 0.6 + M
  = (1.10 − 0.35) × 0.6 + 0.35
  = 0.80 mm
```

沿用 0.80 mm 和 0.35 mm 的例子，两个理想同心圆之间的径向余量为 (0.80 − 0.35) ÷ 2 = 0.225 mm。再把贴装和钻孔的合成偏移投到同一方向，就能检查最窄的一侧还剩多少空间。这个几何值不包含密封垫偏移。

**按紧外壳就恢复，能直接加厚胶垫吗？**

按压同时改变漏隙和腔体体积。先看压痕是否完整，换回同规格垫片重复装配，再决定要改定位还是压缩量。

## 技术资料与延伸阅读

- Rockchip 麦克风结构设计建议 V1.0 · 第 5–8 页 · 资料标注为正在修改，设计定版前请复核器件规格和最新修订。
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro 硬件文档](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM 麦克风阵列测试与验收指南：扬声器、录音一致性与语音功能](/zh/articles/rockchip-microphone-array-test/)
