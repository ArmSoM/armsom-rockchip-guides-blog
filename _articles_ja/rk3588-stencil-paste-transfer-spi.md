---
title: RK3588 のステンシルを 0.10 から 0.12 mm にするとペースト量はどう変わる？
description: 開口面積が一定なら厚さを 20% 増すと理論容積も 20% 増します。Sige7 のような RK3588 基板では試し刷りで実際の転写量を確認します。
excerpt: 開口面積が一定なら厚さを 20% 増すと理論容積も 20% 増します。Sige7 のような RK3588 基板では試し刷りで実際の転写量を確認します。
translation_key: rk3588-stencil-paste-transfer-spi
slug: rk3588-stencil-paste-transfer-spi
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- Sige7
tags:
- RK3588
- BGA
- SMT
image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image: /assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp
social_image_alt: 開口幅、角半径、厚さを分けて指定します。
---

## 図面の解釈をそろえる

推奨資料は角丸正方形に対して 0.325～0.350 mm を直径と表記しています。対辺の距離 w、角半径 r、局所厚 t を明示します。ここでは w を開口幅と仮定します。製造先と確認し、銅箔とレジスト開口は別に指定します。

## 二つの容積を計算する

w = 0.325 mm、r = 0.05 mm とします。四隅で取り除く面積は小さな正方形 4 個分から円 1 個を引いた値です。残りは約 0.10348 mm² で、厚さを掛けると 0.01035 と 0.01242 mm³ です。

```text
A = w² − (4 − π) × r²
V = A × t
V(0.12) / V(0.10) = 1.20
```

![開口幅、角半径、厚さを分けて指定します。](/assets/fae-engineering-20261214/rk3588-stencil-paste-transfer-spi-en.webp)

*開口幅、角半径、厚さを分けて指定します。*

## 印刷結果を比較する

資料はレーザー加工と電解研磨を推奨し、必要に応じ段差も検討します。ペースト、スキージ、版離れ条件を固定し、SPI で BGA 中央と周辺の体積、ずれ、ばらつきを比較します。転写率は実測体積を開口容積で割ります。

どちらも SPI が 0.0090 mm³ と仮定すれば、転写率は薄い方が約 87%、厚い方が約 72% です。これは計算例です。平均で隅の一列の不足を見落とさないよう、各ランドの測定値を残します。

**SPI の体積が同じなら？**

局所厚、目詰まり、版離れを確認します。容積だけ増えれば転写率は下がります。近くの狭ピッチ部品も調べます。

## 技術資料と関連記事

- RK3588 钢网制作推荐 · p. 1
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [RK3588アセンブリおよび貯蔵:退潮、MSL3および焼くレコード](/ja/articles/rk3588-assembly-storage-design/)
