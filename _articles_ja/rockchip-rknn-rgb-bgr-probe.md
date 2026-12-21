---
title: Rockchip NPU の分類が一つに偏るとき、色見本で入力配列を検証する
description: OpenCV によって読み取られた BGR を RGB として扱い、NHWC メモリを NCHW として解釈すると、次元は正しいが意味が間違っているテンソルが生成される可能性があります。
excerpt: OpenCV によって読み取られた BGR を RGB として扱い、NHWC メモリを NCHW として解釈すると、次元は正しいが意味が間違っているテンソルが生成される可能性があります。したがって、モデルは正常に実行されますが、繰り返し奇妙な分類が行われます。まずは手計算できる入力で前処理を検証することで、実際の写真を観察するよりも原因を見つけやすくなります。
translation_key: rockchip-rknn-rgb-bgr-probe
slug: rockchip-rknn-rgb-bgr-probe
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

したがって、モデルは正常に実行されますが、繰り返し奇妙な分類が行われます。まずは手計算できる入力で前処理を検証することで、実際の写真を観察するよりも原因を見つけやすくなります。

## 非対称入力を構築する

左側が赤、右側が青でテスト画像を作成し、隅に小さな緑色のブロックを追加します。モデルにフィードする前に、実際のバイトまたは統計を保存します。赤い部分のチャンネルの順序が間違っている場合は、まず色変換を確認してください。行全体で色が繰り返しずれている場合は、寸法の順序とステップ サイズを再度確認してください。

## 正規化を 1 回だけチェックする

ピクセルの初期範囲、平均値の減算とスケーリングの位置、およびツールチェーンの変換時に同等の処理が設定されているかどうかをリストします。アプリケーションとモデルのフロントエンドで同じプロセスを繰り返し実行すると、スコープ例外が発生します。最初にデータセット全体を実行せずに、各ステップで赤いピクセルの特定の値を比較します。

## 本来のタスクに戻る

テスト チャートはデータ チャネルを検証するために使用され、モデルの精度評価には関与しません。補正後、ラベル付きの小さなサンプルを使用して元のフレームとプレートの最終結果を比較し、このプローブ マップをアプリケーション回帰に保存して、読み取りライブラリを交換したときに色エラーが再導入されるのを防ぎます。

## 赤いプローブの基準値

| ステージ | 赤色領域の単一ピクセルの例 |
| --- | --- |
| 8 ビット RGB | 赤 255 緑 0 青 0 |
| 8ビットBGR | 青 0 緑 0 赤 255 |
| RGB を 255 だけで割ったもの | 赤 1.0 緑 0 青 0 |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 関連する記事

- [Rockchip の YOLO でずれた検出枠を letterbox 座標から復元する](/ja/articles/rockchip-yolo-letterbox-coordinate-map/)
- [RKNN が夜だけ見逃すときのキャリブレーションデータの見直し方](/ja/articles/rockchip-rknn-night-calibration/)
