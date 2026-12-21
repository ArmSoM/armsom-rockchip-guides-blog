---
title: 3 GiB の LPDDR3 が起動時に 2 GiB と認識される理由
description: 同じ 32 ビットバスでも、チップセレクトごとに内部構成が異なる場合があります。LPDDR3 の代替部品を例に 1 GiB の差を計算します。
excerpt: 同じ 32 ビットバスでも、チップセレクトごとに内部構成が異なる場合があります。LPDDR3 の代替部品を例に 1 GiB の差を計算します。
translation_key: lpddr3-chip-select-column-capacity
slug: lpddr3-chip-select-column-capacity
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: production
products:
- CM5
tags:
- LPDDR3
- DDR
- AVL
image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image: /assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp
social_image_alt: 列アドレスを共通化すると CS0 だけ容量が減ります。
---

## 最初に容量が変わる場所を探す

DDR 初期化ログ、ブートローダー、Linux の利用可能メモリを比較します。前の二つが 3 GiB ならデバイスツリーのメモリ範囲と予約領域を先に確認します。初期化段階ですでに少ない場合はダイ構成とトレーニング設定を調べます。

## 片側ずつ計算する

CS0 は 8 Gib の x16 ダイ 2 個で計 2 GiB、CS1 は 8 Gib の x32 ダイ 1 個で 1 GiB です。どちらもデータ幅は 32 ビットですが、この例の列アドレスは CS0 が C0～C10、CS1 は C0～C9 です。

```text
CS0   2 × 8 Gib / 8 = 2 GiB
CS1   1 × 8 Gib / 8 = 1 GiB

CS0   2 GiB × 2¹⁰ / 2¹¹ = 1 GiB
CS1   1 GiB × 2¹⁰ / 2¹⁰ = 1 GiB
```

![列アドレスを共通化すると CS0 だけ容量が減ります。](/assets/fae-engineering-20261215/lpddr3-chip-select-column-capacity-en.webp)

*列アドレスを共通化すると CS0 だけ容量が減ります。*

## CS0 だけが半分になる条件

両方に共通の C0～C9 しか使えない場合、CS0 は列アドレスが 1 ビット減り、届く列数が半分になります。CS1 は元から 10 ビットなので変わりません。合計は 1 GiB と 1 GiB です。これは容量を制限する一例です。

CM5 のようなモジュールはメモリ仕様と注文型番を確認します。この LPDDR3 の例は個別設計向けで、CM5 の実装を示すものではありません。

**2 GiB として量産してよいですか？**

部品型番、構成表、SoC、初期化版をチップのサポート窓口と照合し、全アドレス、温度、冷間起動、周波数切替を評価します。完成モジュールならまず注文型番を確認します。

## 技術資料と関連記事

- Rockchip · Special DDR Components V1.2.0 · RK-SM-YF-C59 · p. 4, 7–8, 17
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [Rockchip DDR 認定ベンダー リスト: 完全な互換性マトリックス](/ja/articles/025-rockchip-ddr-avl/)
