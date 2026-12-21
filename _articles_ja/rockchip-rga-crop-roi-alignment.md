---
title: Rockchip RGA で NV12 の奇数座標から始まる検出領域を切り出す
description: 検出ボックスは浮動小数点座標であり、イメージ アクセラレータはフォーマット、ストライド、および境界の制約を持つ四角形を受け取ります。
excerpt: 検出ボックスは浮動小数点座標であり、イメージ アクセラレータはフォーマット、ストライド、および境界の制約を持つ四角形を受け取ります。モデル フレームが RGA に直接渡される場合、ターゲットがエッジに近い場合にエラーが報告されることがあります。クロップ後の位置の違いを説明しやすくするために、ビジネス フレームと実際のサンプリング フレームを別々に保持する必要があります。
translation_key: rockchip-rga-crop-roi-alignment
slug: rockchip-rga-crop-roi-alignment
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

モデル フレームが RGA に直接渡される場合、ターゲットがエッジに近い場合にエラーが報告されることがあります。クロップ後の位置の違いを説明しやすくするために、ビジネス フレームと実際のサンプリング フレームを別々に保持する必要があります。

## クロマサンプリングから制約を調べる

NV12 のクロマは、水平および垂直の 2×2 ルマ ピクセルによって共有されます。トリミングの開始点とサイズの合法性は、RGA の生成と形式にも依存します。現在の librga サポート テーブルを確認し、その検査インターフェイスを使用して入力および出力の記述を検証し、特定のチップのアライメント ルールをすべてのプラットフォームに一般化しないでください。

## バウンディングボックスの処理

ビジネスの焦点領域が x=101 から始まり、現在の組み合わせには偶数の開始点が必要であると仮定します。これは左に 100 まで拡張でき、右の境界は再計算されます。画面の端に達している場合は、拡張の前後に有効な長方形にトリミングする必要があります。新しいサンプリング フレームに対するビジネス フレームのオフセットを後処理に渡します。

## コーナーを使用して回帰を行う

少なくとも左上、右下、および非常に狭い長方形を選択し、実際の送信パラメータと戻り値を記録します。通常の中央のターゲットは常に通過しますが、角や小さなターゲットも正しく切り取ることができるかどうかは証明できません。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Rockchip librga インターフェイスと制約](https://github.com/airockchip/librga)
- [V4L2 と GStreamer を使用した再現可能なカメラ パイプラインの構築](https://blog.armsom.org/ja/articles/005-v4l2-gstreamer-camera-pipeline/)

## 関連する記事

- [Rockchip の YOLO でずれた検出枠を letterbox 座標から復元する](/ja/articles/rockchip-yolo-letterbox-coordinate-map/)
- [Rockchip の NV12 で右端が乱れ下端が緑になるときの stride と UV オフセット](/ja/articles/rockchip-nv12-row-stride-green-frame/)
