---
title: RK3576 回流焊怎么验收？峰值同为 245 ℃，两条曲线可能差在哪
description: 检查 RK3576 芯片贴装的 SAC305 炉温记录时，先找到实际测点的温度曲线。同样的最高温度，焊点在 220 ℃ 以上停留的时间可能相差十几秒。
excerpt: 检查 RK3576 芯片贴装的 SAC305 炉温记录时，先找到实际测点的温度曲线。同样的最高温度，焊点在 220 ℃ 以上停留的时间可能相差十几秒。
translation_key: rk3576-sac305-reflow-time-above-220
slug: rk3576-sac305-reflow-time-above-220
lang: zh
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- SAC305
- SMT
image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image_alt: 示意曲线标出恒温段、220 ℃ 以上区间与峰值。
---

## 先让曲线对应到板上

在试产板上标出靠近大面积铜皮和较快升温区域的测点，记录热电偶位置、板厚、装载和链速。参考给出升温 1–2 ℃/s、150–180 ℃ 恒温 60–90 秒。温区设定值无法代替板上记录。

## 用两次过线时间算时长

示例中，测点 A 在第 176 秒升过 220 ℃，第 243 秒降回，合计 67 秒，落在参考的 60–80 秒内。测点 B 只有 54 秒，即便两点都达到 245 ℃，B 也要复查。

```text
A    243 s − 176 s = 67 s    ✓  60–80 s
B    246 s − 192 s = 54 s    <  60 s
```

![示意曲线标出恒温段、220 ℃ 以上区间与峰值。](/assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp)

*示意曲线标出恒温段、220 ℃ 以上区间与峰值。*

## 峰值时间单独记录

资料另列峰值 245 ± 5 ℃、峰值时间 15–30 秒，推荐降温斜率绝对值不超过 2 ℃/s。先与工厂约定峰值时间的计算区间，再对照锡膏和同板器件限制调整炉温，复测所有点。

将另一块同配置的试验板旋转 180° 过炉，保持链速和板上测点不变。如果低温点跟着大铜皮走，优先看局部热容量。如果偏差跟着炉内左侧走，再查轨道、风量和装载分布。

**能套用到 CM5 底板连接器吗？**

这组数据针对 RK3576 芯片。CM5 底板应另查连接器规格和对应板号的加工文件。若工单为 CM001，还须核对下列两份文件，底部 100 pin BTB 座优先评估氮气回流以减少氧化。

- CM001 贴片工艺说明.docx
- CM001-1V2_PCBA加工工艺说明-V1.0.docx

## 技术资料与延伸阅读

- RK3576 Reflow 工艺参考 · 第 1 页
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 硬件文档](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 硬件文档](https://docs.armsom.org/armsom-sige5)
- [RK3576 硬件设计入门：最小系统与首次上电检查](/zh/articles/rk3576-hardware-bringup/)
