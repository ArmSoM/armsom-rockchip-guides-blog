---
title: "RK3572 への RKNN3 配布では .rknn と .weight を対で管理する"
description: "YOLOv6 を例に、ファイル転送の失敗、ランタイム互換性、前処理の違いを、最初に失敗する段階から切り分けます。"
excerpt: "YOLOv6 を例に、ファイル転送の失敗、ランタイム互換性、前処理の違いを、最初に失敗する段階から切り分けます。"
translation_key: "rknn3-model-weight-handoff"
slug: "rknn3-model-weight-handoff"
lang: "ja"
date: "2026-12-08"
author: "ArmSoM"
category: "ai"
products: []
tags: ["RKNN3", "RK3572", "YOLOv6", "モデル配布"]
image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image: "/assets/guides-20261208/rknn3-model-manifest.webp"
social_image_alt: "RKNN3 のモデル、重み、基準画像を同じチェックサム一覧で管理"
---

開発機では YOLOv6 が動くのに、別の RK3572 に `.rknn` をコピーすると最初のフレームを処理する前に失敗する。Rockchip の RKNN3 サンプルには、同じ変換で出力した `.weight` も必要です。異なるビルドのファイルでも名前だけは一致することがあります。 [Rockchip YOLOv6 サンプル](https://github.com/airockchip/rknn3-model-zoo/blob/main/examples/yolov6/README.md)

![RKNN3 のモデル、重み、基準画像を同じチェックサム一覧で管理](/assets/guides-20261208/rknn3-model-manifest.webp)

## 基準出力を得たディレクトリでチェックサムを作成する

基準結果が得られたモデルのディレクトリで一つ目のコマンドを実行し、チェックサムファイルも配布します。受け取り側で同じ相対ディレクトリに移動して二つ目のコマンドを実行します。

```bash
sha256sum yolov6n.rknn yolov6n.weight bus.jpg > SHA256SUMS
# 受け取り側で実行
sha256sum -c SHA256SUMS
```

変換先、Toolkit と Runtime の版、元モデル、入力サイズ、色順、正規化、キャリブレーションデータセットの版も記録します。チェックサムは転送したバイト列を検証します。ターゲット上の処理結果は基準入力を使って確認します。

## 最初に失敗する段階を探す

| 症状 | 最初に確認する項目 |
| --- | --- |
| モデルを開けない | 作業ディレクトリ、パス、サイズ、読み取り権限、対になる重みファイル |
| ファイルは開くが初期化に失敗する | 変換先、Runtime とドライバーの対応関係、アプリのビルド |
| 推論は完了するが検出枠がずれる | 拡縮率、余白、RGB/BGR、しきい値、ラベル順、後処理の版 |
| 最初の画像は通るが後続で失敗する | 失敗した入力、バッファの所有者、同期と解放順 |

## リリースに基準画像を添える

配布可能な画像とそのハッシュ、期待するクラス、おおよその枠座標、数値の許容差を保存します。まず未変更のデモで、次に自社アプリで同じ画像を処理します。自社アプリだけ枠がずれる場合は、量子化をやり直す前に拡縮率と余白を記録します。自社モデルに置き換える際も、モデル、重み、テスト入力に同じリリース番号を付けます。 [RKNN3 Toolkit](https://github.com/airockchip/rknn3-toolkit) · [ArmSoM NPU 開発入門](/ja/articles/rockchip-npu-rknn2-rknn3-getting-started/)
