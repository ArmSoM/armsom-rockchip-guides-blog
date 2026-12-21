---
title: OV9281 の 120 fps と 156 mW はどの条件を表すのか
description: Rockchip カメラボードで解像度、CSI-2 の転送量、センサーの消費電力を個別に確かめる。
excerpt: Rockchip カメラボードで解像度、CSI-2 の転送量、センサーの消費電力を個別に確かめる。
translation_key: ov9281-frame-rate-power-conditions
slug: ov9281-frame-rate-power-conditions
lang: ja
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
social_image_alt: OV9281 のフル解像度 RAW10 を CSI-2 の 2 レーンに配分した有効転送量
---

製品概要にはフル解像度での最大フレームレートと動作時消費電力が載っています。出力方式、ビット深度、露光時間、温度の組み合わせごとの消費電力までは示されていません。

## 受信側の帯域を見積もる

1280×800、120 fps、RAW10 の有効画素だけで 1.2288 Gbit/s になります。CSI-2 のデータレーンが 2 本なら各 614.4 Mbit/s で、さらにパケットのオーバーヘッドが加わります。並列 DVP はバス幅、画素クロック、ブランキングを使って計算します。

```text
1280 × 800 × 120 × 10 = 1,228,800,000 bit/s
1,228,800,000 ÷ 2 = 614,400,000 bit/s
1,000 ms ÷ 120 ≈ 8.33 ms
```

![OV9281 のフル解像度 RAW10 を CSI-2 の 2 レーンに配分した有効転送量](/assets/engineering-notes-20261208/ov9281-frame-rate-power-conditions.webp)

## 取り込み時のフレームを数える

モード、ビット深度、露光時間、入力クロックを固定します。120 fps の周期は約 8.33 ms です。連続撮影したフレームの連番とタイムスタンプで欠落を確認します。プレビュー画面の更新頻度には表示側の制約も含まれます。

たとえば 10 秒で 1,200 枚は平均 120 fps です。約 16.7 ms の間隔の直後に極端に短い間隔があれば、生の時刻情報とキャプチャーキューを確認します。

## 電力の測定点を決める

メーカーの記載は動作時 156 mW、待機時 150 µA です。センサー単体と比較するには各電源レールの電圧と電流を測り、その積を合計します。基板入力での測定値にはレギュレーターの損失や周辺部品も含まれます。測定点とともにインターフェース、動作モード、温度を記録します。

## 技術資料と関連記事

- [OMNIVISION · OV9281](https://www.ovt.com/products/ov9281/)
- [OV9281 Product Brief v1.4 (PDF)](https://www.ovt.com/wp-content/uploads/2024/05/OV9281-PB-v1.4-WEB.pdf)
- [Rockchip VI ドライバー: ISP、VICAP、センサーおよびカメラのデバッグ](/ja/articles/074-rockchip-vi-driver/)
