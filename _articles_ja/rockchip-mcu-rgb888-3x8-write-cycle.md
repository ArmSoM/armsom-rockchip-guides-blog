---
title: MCU 液晶を RGB888_3X8 に変えると 60 Hz に届かない理由
description: 解像度が同じでも 1 画素の転送回数は 3 倍になります。8080 インターフェースの書き込み周期をデバイスツリーの変更前に確認します。
excerpt: 解像度が同じでも 1 画素の転送回数は 3 倍になります。8080 インターフェースの書き込み周期をデバイスツリーの変更前に確認します。
translation_key: rockchip-mcu-rgb888-3x8-write-cycle
slug: rockchip-mcu-rgb888-3x8-write-cycle
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- CM1
tags:
- MCU
- RGB888
- '8080'
image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image: /assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp
social_image_alt: 同じパネルでもバス形式で必要クロックが変わります。破線は例の上限です。
---

## ブランキングとバス形式を含める

例ではブランキング込みで横 345、縦 505、1 転送に 9 クロックを使います。1 画素 1 転送なら 60 Hz で 94.0815 MHz です。`MEDIA_BUS_FMT_RGB888_3X8` は 3 バイトを別々に送るため 282.2445 MHz が必要です。

## 最短周期から上限を計算する

1 転送に最低 66 ns 必要とすると、9 クロックにそれ以上の時間を確保します。この条件で上限は約 136.36 MHz です。単純にクロックを 3 倍にするとパネルの条件を外れます。

```text
60 × 345 × 505 × 9 × 1 =  94 081 500 Hz
60 × 345 × 505 × 9 × 3 = 282 244 500 Hz
9 / (66 × 10⁻⁹ s)       ≈ 136.36 MHz
24 × 345 × 505 × 9 × 3 = 112 897 800 Hz
```

![同じパネルでもバス形式で必要クロックが変わります。破線は例の上限です。](/assets/fae-engineering-20261215/rockchip-mcu-rgb888-3x8-write-cycle-en.webp)

*同じパネルでもバス形式で必要クロックが変わります。破線は例の上限です。*

## 試せる動作点を探す

3 転送のまま 24 Hz にすると約 112.90 MHz、1 転送は約 79.7 ns です。パネルが対応する場合はコントローラー上限、分周結果、書き込みパルス幅、データのセットアップと保持時間を確認します。色帯を表示して WR を測ります。

CM1 用の独自キャリアでは画素あたりの回数、最短周期、WR の実測値を一緒に記録します。例の値はモジュールの初期設定ではありません。

**24 Hz をそのまま採用できますか？**

満たしたのは一つの条件だけです。配線、リフレッシュ範囲、初期化、動きの見え方も確認します。60 Hz 必須ならバス幅やパネルを見直します。

## 技術資料と関連記事

- Rockchip · RGB and MCU Interfaces V1.1.0 · RK-YH-YF-483 · p. 17–19
- [ArmSoM CM1](https://www.armsom.org/cm1) · [CM1 ハードウェア資料](https://docs.armsom.org/armsom-cm1)
- [Rockchip RGB/MCU 開発者ガイド: ピン マッピング、パネル、SPI、タイミング](/ja/articles/052-rockchip-rgb-mcu/)
