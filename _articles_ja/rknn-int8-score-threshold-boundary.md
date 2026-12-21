---
title: RKNN の INT8 検出がしきい値付近で消える理由を確かめる
description: 候補一つの整数値を逆量子化し、後処理で除外された位置を追跡します。
excerpt: 候補一つの整数値を逆量子化し、後処理で除外された位置を追跡します。
translation_key: rknn-int8-score-threshold-boundary
slug: rknn-int8-score-threshold-boundary
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: ai
products: []
tags:
- RKNN
- INT8
- post-processing
image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image: /assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp
social_image_alt: 同じ出力テンソルの三つの整数がしきい値前後のスコアに対応する例
---

## スコアの出力を特定する

入力画像、モデル、候補の位置を固定します。出力番号、型、量子化方式、スケール、ゼロ点を記録します。座標、クラススコア、補助的な合計スコアは別のパラメーターを持つことがあります。ランタイムが浮動小数点で返した出力はそのまま使います。

## 境界の三点を手計算する

テンソル単位のアフィン量子化でスコアを出す場合、実数値は (q − zp) × scale です。スケールが 0.02、ゼロ点が −5 なら、19、20、21 はそれぞれ 0.48、0.50、0.52 になります。しきい値 0.50 で真ん中が残るかは、比較に等号を含めるかで決まります。

```text
scale = 0.02     zp = -5
q = 19     (19 + 5) × 0.02 = 0.48
q = 20     (20 + 5) × 0.02 = 0.50
q = 21     (21 + 5) × 0.02 = 0.52
```

![同じ出力テンソルの三つの整数がしきい値前後のスコアに対応する例](/assets/engineering-notes-c-20261208/rknn-int8-score-threshold-boundary-en.webp)

## 候補の経路を追う

対象位置の生値と復元値を出し、予備選別、クラス選択、NMS の各段階で候補数を記録します。出力がロジットなら、確率と比較する前にモデル所定の活性化を適用します。全体のしきい値を動かす前に符号、丸め、比較演算子を照合します。

この三つの値を後処理の回帰テストに使えます。復元スコアを比較し、NMS の直前で候補数を数えます。しきい値を超える条件なら一つ、等しい場合も含めるなら二つ残ります。ここで個数が違えば前段のフィルターを調べます。

## 技術資料と関連記事

- [Rockchip · RKNN Model Zoo / YOLOv8 postprocess.cc](https://github.com/airockchip/rknn_model_zoo/blob/main/examples/yolov8/cpp/postprocess.cc)
- [RKNN2 SDK V2.5.0・定量化、ハイブリッド定量化、QAT](/ja/articles/rknn-v250-sdk-guide-quantization/)
