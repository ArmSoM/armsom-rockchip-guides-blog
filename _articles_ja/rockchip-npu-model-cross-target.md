---
title: RK3588 の RKNN モデルを RK3576 に移す際の再変換と検証
description: RKNNツールによって両方ともサポートされるプラットフォームの場合でも、コンパイルターゲットと実行時の制約をチェックする必要があります。
excerpt: RKNNツールによって両方ともサポートされるプラットフォームの場合でも、コンパイルターゲットと実行時の制約をチェックする必要があります。 ONNX、キャリブレーション サンプル、変換スクリプトをソース アセットとして使用して、各ターゲットの明確な変換結果を保存します。このようにして、Sige7 で引き継がれた検出モデルを順番に Sige5 に移植することができます。
translation_key: rockchip-npu-model-cross-target
slug: rockchip-npu-model-cross-target
lang: ja
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Rockchip
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

ONNX、キャリブレーション サンプル、変換スクリプトをソース アセットとして使用して、各ターゲットの明確な変換結果を保存します。このようにして、Sige7 で引き継がれた検出モデルを順番に Sige5 に移植することができます。

## 比較開始点を同じに保つ

まず、元のモデル チェック値、入力テンソルの意味、および通常シーンと境界シーンをカバーする一連の画像をフリーズします。 2 つの変換構成でターゲット プラットフォームを明示的に設定し、オペレータまたは精度関連のアラームを保存します。ファイル名を変更するだけでターゲットチップにラベルを付けないでください。

## どの層が変化し始めるかを比較する

元のフレーム出力、変換された出力、およびボード端の出力を順番に比較します。色の順序や拡大縮小方法によって入力データが変更された場合は、最初に均一に入力してください。分類を判断するには、上位のいくつかと信頼レベルを比較できます。検出の判断はフレームの位置と後処理のしきい値にも依存します。

## 不一致を検出するためのデプロイメントを有効にする

ターゲット ボードの識別とモデルの概要をアプリケーション構成に保存し、ロード段階で実際に選択されたファイルを記録します。回帰レポートには、ボード タイプごとに精度率、時間のかかる分布、および失敗したサンプルがリストされ、単一のサンプルがクロスプラットフォームの完了として「フレーム化された」ものとして扱われるのを回避します。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)
- [Rockchip RKNN Model Zoo](https://github.com/airockchip/rknn_model_zoo)

## 関連する記事

- [Rockchip RKNN のモデル、ランタイム、システムイメージをそろえて現場に渡す](/ja/articles/rockchip-rknn-host-runtime-manifest/)
- [Rockchip NPU の分類が一つに偏るとき、色見本で入力配列を検証する](/ja/articles/rockchip-rknn-rgb-bgr-probe/)
