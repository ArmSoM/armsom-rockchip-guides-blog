---
title: Rockchip の YOLO でずれた検出枠を letterbox 座標から復元する
description: 検出カテゴリは正しいですが、フレームが常に高すぎるか低すぎます。
excerpt: 検出カテゴリは正しいですが、フレームが常に高すぎるか低すぎます。一般的な理由は、後処理で補助エッジを差し引くのを忘れていることです。 Rockchip ボード上で YOLO を調整する場合、元の画像サイズ、拡大縮小されたサイズ、および実際の 4 辺パディングを同時に記録する必要があります。モデルの入力サイズだけでは、すべての変換を復元することはできません。
translation_key: rockchip-yolo-letterbox-coordinate-map
slug: rockchip-yolo-letterbox-coordinate-map
lang: ja
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige7
tags:
- Rockchip
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

一般的な理由は、後処理で補助エッジを差し引くのを忘れていることです。 Rockchip ボード上で YOLO を調整する場合、元の画像サイズ、拡大縮小されたサイズ、および実際の 4 辺パディングを同時に記録する必要があります。モデルの入力サイズだけでは、すべての変換を復元することはできません。

## 中心点を手動で計算します

倍率は1280×720から640×640、倍率は0.5、有効画面は640×360です。中央の端を埋めたい場合は、上下に 140 ピクセルを追加します。ネットワーク入力の点 (320,320) は、元の画像の (640,360) に戻ります。垂直座標は、まず 140 減算し、次に 0.5 で割る必要があります。

## 実画像の丸め処理

新しいサイズが奇数の場合、上下または左右の補助エッジが 1 ピクセル異なる場合があります。前処理で実際に使用された左と上のオフセットと有効な幅と高さは保持され、逆変換時に再利用されます。固定の幅と高さに拡大するには、それぞれ水平方向と垂直方向の拡大縮小率を使用します。

## エラーが見られるサンプルを選択する

回帰には左上隅近くのマークと下部近くのマークを使用し、水平画面と垂直画面の両方を同時にテストします。中央のボックスは正しいように見えても、エッジのエラーが増加する場合は、座標単位、幅と高さの順序、および画像境界へのトリミングのタイミングを確認してください。

## 例の 2 つの座標を復元します

| モデル入力座標 | 元の画像座標 | の意味 |
| --- | --- | --- |
| 320 × 320 | 640 × 360 | 画面中央 |
| 0 × 140 | 0 × 0 | 有効画面左上隅 |
| 0 × 0 | は補足領域に該当します | をターゲットの左上隅として直接使用することはできません |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)
- [Rockchip librga インターフェイスと制約](https://github.com/airockchip/librga)

## 関連する記事

- [Rockchip RGA で NV12 の奇数座標から始まる検出領域を切り出す](/ja/articles/rockchip-rga-crop-roi-alignment/)
- [Rockchip NPU の分類が一つに偏るとき、色見本で入力配列を検証する](/ja/articles/rockchip-rknn-rgb-bgr-probe/)
