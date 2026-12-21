---
title: Orange Pi と ArmSoM で共用する CSI カメラの調達仕様を決める
description: 供給者が「MIPI がサポートされています」と言うだけでは、注文書を開くのに十分ではありません。
excerpt: 供給者が「MIPI がサポートされています」と言うだけでは、注文書を開くのに十分ではありません。カメラ モジュールは、センサー、レンズ、ケーブル、ボード インターフェイス、ドライバーに及びます。 Orange Pi と ArmSoM をモジュールでカバーしたい場合は、プラットフォームごとに独立した組み合わせをリストし、サンプルを出荷するために観察可能な結果を​​設定する必要があります。
translation_key: orange-pi-csi-sensor-purchase-list
slug: orange-pi-csi-sensor-purchase-list
lang: ja
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

カメラ モジュールは、センサー、レンズ、ケーブル、ボード インターフェイス、ドライバーに及びます。 Orange Pi と ArmSoM をモジュールでカバーしたい場合は、プラットフォームごとに独立した組み合わせをリストし、サンプルを出荷するために観察可能な結果を​​設定する必要があります。

## サプライヤーに検証可能な材料番号を提供してもらいます

センサーおよびモジュールの材質番号、コネクタのピン図、ケーブルの同じ側または異なる側、必要なクロックおよびチャネル構成を尋ねます。撮影にオートフォーカスや赤外線切り替えが必要な場合は、対応するアクチュエーターとドライバーを確認してください。同じセンサーを備えた 2 つのモジュールは、異なる電源とレンズを使用する場合があります。

## 「使用可能」を特定のアクションに分割する

選択したシステムバージョンでデバイスを識別し、指定された解像度とフレームレートを安定して出力し、屋内および低照度の元の画像を保持する必要があります。ドキュメント スキャンの使用例では、エッジの鮮明さに焦点を当てます。動くターゲットの場合は、露光時間とスミアに注意してください。

## プロトタイプ合格後のロックの組み合わせ

サンプル ラベル、ドライバーのバージョン、レンズの焦点距離、ケーブル モデルを保存します。バッチ納品前の抜き取り検査にも同じ校正チャートを使用します。サプライヤーがレンズまたは基板側コネクタを変更する場合は、対応する項目を再確認する必要があります。

## サンプル注文にはどのフィールドを含める必要がありますか?

| プロジェクト | 記入内容 |
| --- | --- |
| 光学 | モジュールとレンズの材料番号と視野要件 |
| 電気 | ピン図と両端の接触方向 |
| ソフトウェア | ボード番号、イメージ、ドライバー |
| 承諾 | 解像度、露光環境および図例 |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Orange Pi 5 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)
- [V4L2 と GStreamer を使用した再現可能なカメラ パイプラインの構築](https://blog.armsom.org/ja/articles/005-v4l2-gstreamer-camera-pipeline/)

## 関連する記事

- [Raspberry Pi カメラが Sige7 で映らないときにメディア経路をたどる](/ja/articles/pi-camera-to-rk-media-graph/)
- [Radxa の DSI ケーブルで両端の FPC 接点の向きを確かめる](/ja/articles/radxa-display-fpc-cable-orientation/)
