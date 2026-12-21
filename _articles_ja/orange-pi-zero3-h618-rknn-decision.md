---
title: Orange Pi Zero 3 の画像認識を RKNN に移すとき、既存コードのどこを残せるか
description: Orange Pi Zero 3 は Allwinner H618 を使用しています。
excerpt: Orange Pi Zero 3 は Allwinner H618 を使用しています。すでに実行されているカメラ読み取り、メッセージ レポート、Web ページ表示は移行アセットとして使用でき、Rockchip NPU の RKNN リンクはツール チェーンをサポートするハードウェアに配置する必要があります。まず、既存の手順のどのステップが最も時間がかかるかを見てみましょう。
translation_key: orange-pi-zero3-h618-rknn-decision
slug: orange-pi-zero3-h618-rknn-decision
lang: ja
date: '2026-12-03'
author: ArmSoM
category: ai
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

すでに実行されているカメラ読み取り、メッセージ レポート、Web ページ表示は移行アセットとして使用でき、Rockchip NPU の RKNN リンクはツール チェーンをサポートするハードウェアに配置する必要があります。まず、既存の手順のどのステップが最も時間がかかるかを見てみましょう。

## 推論を独立した関数にする

入力画像、モデルの予想サイズ、カテゴリテーブル、および出力フィールドの意味を保存する。同じインターフェイスを使用して、最初に元の CPU 実装を呼び出し、次に Sige5 上の変換されたモデルに接続します。ビジネス層は結果を読み取るだけであり、通知または記録ロジックを独立して検証できます。

## 2 つの実装が同じ入力を参照できるようにします

記録ファイルからフレームを取り出し、色、トリミング、およびスケーリング方法を修正します。まず、ターゲットの場所、カテゴリのランキング、信頼度の変化を比較し、次にリアルタイム カメラを導入します。結果の違いがリアルタイム入力でのみ発生する場合は、カメラと前処理のタイミングに焦点を移す必要があります。

## マシン全体の消費電力と遅延を評価

実際の実行時間、フレームレート、電源条件を選択し、同一タスクにおける平均消費電力と応答遅延を測定します。軽くスケジュールされたスナップショットで十分かもしれませんが、継続的なマルチチャネル推論はハードウェアを変更する価値がある場合があります。判断は現場の作業頻度に戻る必要があります。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Orange Pi Zero 3 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepizero3.conf)
- [Rockchip RKNN-Toolkit2](https://github.com/airockchip/rknn-toolkit2)

## 関連する記事

- [Raspberry Pi Zero 2 W のカメラに画像認識を加えるとき、NPU は必要か](/ja/articles/pi-zero-camera-event-budget/)
- [RK3588 の RKNN モデルを RK3576 に移す際の再変換と検証](/ja/articles/rockchip-npu-model-cross-target/)
