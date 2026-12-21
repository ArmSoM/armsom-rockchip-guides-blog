---
title: Raspberry Pi タッチ端末の画面選び：DSI と HDMI＋USB タッチの違い
description: パネルが頻繁に変更されるセルフサービス端末と、長年固定された画面素材を使用する組み込み製品では、インターフェイス要件が異なります。
excerpt: パネルが頻繁に変更されるセルフサービス端末と、長年固定された画面素材を使用する組み込み製品では、インターフェイス要件が異なります。 Raspberry Pi または ArmSoM CM5 キャリアボードを設計する場合、パネルの単価に加えて、ドライバーの適応、タッチ バックホール、ワイヤーハーネスのスペース、およびオンサイト交換時間も計算する必要があります。
translation_key: pi-dsi-hdmi-field-panel-choice
slug: pi-dsi-hdmi-field-panel-choice
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Raspberry Pi
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

Raspberry Pi または ArmSoM CM5 キャリアボードを設計する場合、パネルの単価に加えて、ドライバーの適応、タッチ バックホール、ワイヤーハーネスのスペース、およびオンサイト交換時間も計算する必要があります。

## まず、画面が壊れた場合の交換方法を尋ねます。

HDMI ディスプレイと USB タッチは通常、画像とタッチを 2 つの明確なリンクに分離します。交換する場合でも、画面のタイミング、電源供給、タッチプロトコルを確認する必要があります。 DSI により外部コネクタの使用量を減らすことができますが、パネル コマンド、チャネル、コネクタのピン配置を確認する必要があります。両方のプランをケーシングの断面図に描きます。

## 設置方向の変更をシミュレートします

4 つの角の番号を持つ同じテスト画像を選択し、画面とタッチの回転をそれぞれ確認します。画面が垂直方向になっていても、タッチ スクリーンが水平方向に報告されている場合は、右上隅を指でタップすると、もう一方の隅がトリガーされる可能性があります。レコードのローテーションは、デスクトップ、アプリケーション、または入力デバイスの構成によって処理されます。

## 総コストに基づいて意思決定を行う

試作が小ロットで行われ、パネル交換が頻繁に行われる場合は、デバッグ時間も含めて比較する必要があります。固定バッチとコンパクトなスペースのプロジェクトの場合、ケーブルの曲げ、バックライトの寿命、および材料の準備を評価に含める必要があります。最後に、テストに合格した画面モデルとキャリア ボード バージョンの組み合わせが保持されます。

## ボードの技術資料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-cm5) · [CM5 · 製品ページ](https://www.armsom.org/cm5)
- [Raspberry Pi コンピューティング モジュールとキャリア ボードのドキュメント](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [DRM KMS の多表示はRockchip RK3588 および RK3576 で持ち上がります](https://blog.armsom.org/ja/articles/007-drm-kms-multi-display/)
- [Raspberry Pi公式CM表示インターフェース説明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## 関連する記事

- [Raspberry Pi CM4 用キャリアボードの DSI 画面は ArmSoM CM5 で使えるか](/ja/articles/pi-cm4-carrier-dsi-audit/)
- [Radxa の 2 画面サイネージで再起動後も表示先を固定する](/ja/articles/radxa-dual-display-connector-identity/)
