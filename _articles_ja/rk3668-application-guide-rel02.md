---
title: "RK3588 から RK3668 へ。Linux 移行前に確認すること"
description: "現行ボードで出荷用バイナリを調べ、カメラ使用時の負荷を記録します。RK3668 の評価機が届いたら、同じ条件で比較できます。"
excerpt: "現行ボードで出荷用バイナリを調べ、カメラ使用時の負荷を記録します。RK3668 の評価機が届いたら、同じ条件で比較できます。"
translation_key: "rk3668-application-guide-rel02"
slug: "rk3668-application-guide-rel02"
lang: "ja"
date: "2026-11-06"
last_modified_at: "2026-12-24"
author: "ArmSoM"
category: "ai"
products: ["Sige7"]
tags: ["RK3588","RK3668","Linux","AArch64","MIPI CSI"]
image: "/assets/rk3668-linux/stages-ja.svg"
social_image: "/assets/rk3668-linux/stages-ja.png"
social_image_alt: "カメラの 3 段階テスト"
---

プレビューは 30 fps で動いていても、録画を始めた途端にコマ落ちすることがあります。ボード、カーネル、エンコーダーを一度に替えると原因を絞れません。まず RK3588 で同じ負荷を再現できる手順を残します。

ここでは Linux を搭載した ArmSoM Sige7 を例にします。記録表の RK3668 欄は実機で試すまで空欄にします。Sige8 の実測結果はまだありません。

## 1. 実行ファイルと共有ライブラリを確認する

GNU Binutils を導入した Linux 開発機で配布ディレクトリを開きます。例のパスを実際のプログラムとカメラ用ライブラリのパスに置き換えてください。ファイルを実行せずに調べられます。

```bash
export LC_ALL=C
readelf -h ./bin/vision | grep -E "Class:|Machine:"
readelf -h ./lib/libcamera_vendor.so | grep -E "Class:|Machine:"
readelf -d ./bin/vision | grep NEEDED
```

64 ビット Arm 用なら **ELF64** と **AArch64** の両方を確認します。ELF64 プロセスには ELF32 のカメラプラグインを読み込めません。arm64 版を入手するか再ビルドします。NEEDED に出た依存先と実行時に読み込むプラグインも対象です。

ヘッダーの一致は最初の確認です。OS イメージ、カーネル、C ライブラリ、NPU ランタイム、ドライバーのバージョンも記録します。

## 2. 負荷を一つずつ増やす

同じセンサーを 1920 × 1080、30 fps に固定します。例として 5 分間の予熱後、各条件を 10 分ずつ 3 回測ります。被写体、モデル、入力サイズ、冷却、電源は固定し、録画には同じ SSD とエンコード設定を使います。

![カメラの 3 段階テスト](/assets/rk3668-linux/stages-ja.svg)

| 試験 | 有効な処理 | 記録項目 |
|:--|:--|:--|
| A | 取り込み | フレーム番号の欠落と実効 fps |
| B | A + 推論 | キューの深さ、推論時間、p95 遅延 |
| C | B + 録画 | 書き込み停止、欠落フレーム数、最高温度 |

フレーム到着と検出完了を同じ単調時計で記録し、フレーム ID で対応付けます。完了したフレームの 95% が収まる時間が p95 です。処理の遅いフレームを捨てて見かけの値が良くならないよう、欠落数も別に記録します。

## 3. 最初に変化した試験を調べる

A で欠落する場合はセンサーモード、ドライバー、バッファーを確認します。B と C が遅い場合は拡縮、色変換、推論を別々に測ります。C だけ止まる場合はエンコーダーのキューと書き込み時刻を照合し、録画を切って B を再試験します。

## 4. 新しいボードで再測定する

RK3668 評価機では 1 台のカメラから始め、次に 2 台目を接続します。変換後のモデルを固定画像セットで動かし、元の出力と照合します。精度、遅延、欠落数の合格条件を事前に決め、カメラやドライバーの変更は結果に併記します。

**[RK3588・RK3668 比較記録シートをダウンロード（CSV）](/assets/rk3668-linux/rk3588-rk3668-ja.csv)**

## ボードと参考資料

- [RK3668 の仕様とサンプルの予定](https://www.armsom.org/ja/post/rk3668-application-guide-44-tops-npu-all-9-slides-and-pdf-download)
- [ArmSoM Sige8 RK3668 基板の設計案とインターフェースを見る](https://www.armsom.org/ja/armsom-sige8)
- [ArmSoM Sige7 のハードウェアとソフトウェア資料](https://docs.armsom.org/armsom-sige7)
- [GNU Binutils · readelf](https://sourceware.org/binutils/docs/binutils/readelf.html)
