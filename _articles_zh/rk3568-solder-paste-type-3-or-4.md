---
title: RK3568 贴片选 Type 3 还是 Type 4 锡膏？先看整板最窄的钢网开口
description: RK3568 的 0.65 mm 球距可以考虑两种粉径。用 200 µm 和 185 µm 两个矩形开口，算出什么情况下值得试印 Type 4，什么情况下要先复核钢网。
excerpt: RK3568 的 0.65 mm 球距可以考虑两种粉径。用 200 µm 和 185 µm 两个矩形开口，算出什么情况下值得试印 Type 4，什么情况下要先复核钢网。
translation_key: rk3568-solder-paste-type-3-or-4
slug: rk3568-solder-paste-type-3-or-4
lang: zh
date: '2026-12-29'
author: ArmSoM Editorial
category: production
products:
- Sige3
tags:
- RK3568
- RK3568B2
- SMT
- SAC305
- BGA
- SPI
image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image: /assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp
social_image_alt: 同一个 200 µm 矩形钢网开口，五颗 Type 3 上限颗粒超出 25 µm，五颗 Type 4 颗粒余下 10 µm。
---

**如果一张钢网上最窄的长方形开口是 200 µm，建议先用 Type 4 做试印。** 假如同版还有一道 185 µm 的窄孔，先把它标出来交给钢网厂复核。只看 RK3568 的球距，这两个风险点都容易漏掉。

[ArmSoM Sige3](https://www.armsom.org/sige3) 采用 RK3568B2，具体型号见 [Sige3 硬件文档](https://docs.armsom.org/armsom-sige3)。下面用同系列定制主板的试产准备举例。两处开口均为假设值，未引用 Sige3 的生产钢网或实测记录。采购成品板时不需要做这项选型。

## 一张板上，哪颗器件决定锡膏粒度？

SAC305 描述合金成分，Type 3 和 Type 4 描述锡粉粒度。两罐都印着 SAC305，印刷表现也可能不同。先把芯片完整料号与封装图对上，再查 [RK3568 封装与球位](/zh/articles/rk3568-package-pin-reference/)。其中 0.65 mm 指相邻焊球的中心距。画钢网时还要单独标出开口形状、宽度和局部厚度。

Rockchip 的选型表把 0.80 mm 和 0.65 mm 间距列在 Type 3 至 Type 4 一组，0.50 mm 和 0.40 mm 对应 Type 4。同一面共用一种锡膏时，如果旁边有个 0.40 mm 间距的连接器，工艺工程师就有理由先试 Type 4。接着要看这张钢网最难印的孔，包括连接器和小型无源器件附近的孔。

## 把 200 µm 的短边换算成粒度余量

按 [Indium 钢网与粉径指南](https://www.indium.com/wp-content/uploads/2025/03/Powder-Choice-and-Stencil-Design-Guidelines-APPNOTE-97742-A4-R4-1.pdf)（表单 97742，R4，第 1 页），长方形开口可先按短边能否容纳五颗上限粒径的锡粉来筛选。下面所有尺寸都用 µm。余量等于开口短边减去五倍上限粒径。

| 类型 | 粒径范围 | 5 倍上限 | 余量 |
|---|---:|---:|---:|
| Type 3 | 25–45 | 225 | −25 |
| Type 4 | 20–38 | 190 | +10 |

![同一个 200 µm 矩形钢网开口，五颗 Type 3 上限颗粒超出 25 µm，五颗 Type 4 颗粒余下 10 µm。](/assets/fae-engineering-20261229/rk3568-solder-paste-type-3-or-4-en.webp)

*蓝色虚线代表开口两侧。示意图按粒径范围的上限作图，实际锡膏中的颗粒大小和排列会有差异。*

这 10 µm 也是很小的余量。假设钢网厂给出的实际短边下限是 188 µm，按下限复算就得到 188 − 190 = −2 µm。向供应商要最小成品开口及公差，比单看设计图上的 200 µm 更有用。圆孔和方孔在该指南中另有判据，不能套用这个五颗粒算例。

## 用 Python 把整张钢网的窄孔列出来

从同一面、同一次印刷的钢网数据里筛出长方形孔。先统一成微米，再把短边和长边按顺序写入 `rect.csv`。例如 0.200 mm 写成 200。下例使用两个虚构位号。

```text
ref,short_um,long_um
J1,200,450
U2,185,400
```

将下段保存为 `check_rect.py`，使用 Python 3.9 或更高版本的标准库即可。遇到零值、方孔或颠倒的长短边，程序会在对应位号停止，修正输入后重新运行。

```python
import csv
from decimal import Decimal

with open("rect.csv", encoding="utf-8-sig", newline="") as f:
    for row in csv.DictReader(f):
        a = Decimal(row["short_um"])
        b = Decimal(row["long_um"])
        if not (a.is_finite() and b.is_finite() and 0 < a < b):
            raise ValueError(row["ref"])
        for grade, d in [(3, 45), (4, 38)]:
            margin = a - 5 * d
            print(row["ref"], f"T{grade}", f"{margin:+f}", "um")
```

在这两个文件所在的目录运行。

```bash
python3 check_rect.py
```

示例输出中 `um` 代表 µm，正负号表示相对参考宽度的余量。

```text
J1 T3 -25 um
J1 T4 +10 um
U2 T3 -40 um
U2 T4 -5 um
```

J1 给 Type 4 留了 10 µm，U2 却差 5 µm。整板都用 Type 4 时，先查 U2 的尺寸是否抄自铜焊盘、单位是否正确、钢网是否有局部减薄。减薄会改变脱模条件，短边余量依旧是 −5 µm。孔宽确认无误后，请钢网厂和锡膏供应商共同评审，避免自行放大开口引入连锡。

## 09:00 取出的锡膏，午班什么时候能开封？

RK3568 参考给出 SAC305、助焊剂占比 10%–11.5%、冷藏 2–10 °C、常温回温 3–4 小时。先核对具体锡膏的技术数据表（TDS）、批号和保存记录。按这段回温时间排班，09:00 取出，12:00 到 13:00 安排检查。容器保持密封，让锡膏自然达到室温。到点仍偏冷就延后开封，避免强制加热。记录取出、确认温度、开封、上网四个时间，分别管理开封后使用期与钢网上的可使用时间。另见 [Kester 锡膏处理指南](https://www.kester.com/Portals/0/Documents/Knowledge%20Base/Kester-Solder-Paste-Handling-Guidelines-Solder-Paste-Americas-EN-24Jun21-RB.pdf?ver=2021-07-01-112336-357) 第 2 页。

## 试印通过要留下什么证据？

1. **看同一位置的一组数据。** 固定钢网版本、刮刀参数和支撑，用锡膏检测（SPI）分别记录 J1、U2 及一组正常开口的体积、面积和偏移。比较连续印刷与停机再印的首板。按该产品批准的限值验收，五颗粒计算只做初筛。
2. **按缺陷分布排查。** 只有 U2 持续少锡时，先查堵孔、孔壁与脱模。多处同向偏移时，先核对对位和支撑。可参考 [钢网厚度与实际转移量算例](/zh/articles/rk3588-stencil-paste-transfer-spi/) 的测量方法，保留本板自己的尺寸。
3. **单独验证回流。** RK3568 的 SAC305 参考列出 220 °C 以上 60–90 秒、峰值 245 ± 5 °C。让工厂提交板上实测曲线，再与锡膏 TDS 和同板元件耐温限制核对。把已签核的试印记录和曲线一起放进 [量产检查清单](/zh/articles/rockchip-hardware-production-checklist/)。

器件参考为 Rockchip, *RK3568 Reflow* 工艺参考（公开单页，未标版本与日期），第 1 页 §1 锡膏使用指南及 §2 SMT Reflow。实际生产前，请复核所用 RK3568B2 料号的现行封装与工艺文件。
