---
title: Raspberry Pi カメラが Sige7 で映らないときにメディア経路をたどる
description: カメラ ケーブルは、クロスプラットフォーム移植中に購入する最も間違いやすい付属品です。
excerpt: カメラ ケーブルは、クロスプラットフォーム移植中に購入する最も間違いやすい付属品です。まずはセンサーのモデル、ケーブルのピン、方向、チャンネル、電圧を確認し、Raspberry Piのカメラコマンドを置き換える方法を検討します。同じ数のピンを持つインターフェイスでも、電源と信号を異なる場所に接続できます。
translation_key: pi-camera-to-rk-media-graph
slug: pi-camera-to-rk-media-graph
lang: ja
date: '2026-12-03'
author: ArmSoM
category: camera
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

まずはセンサーのモデル、ケーブルのピン、方向、チャンネル、電圧を確認し、Raspberry Piのカメラコマンドを置き換える方法を検討します。同じ数のピンを持つインターフェイスでも、電源と信号を異なる場所に接続できます。

## 3 つのリンクを順番に確認してください

最初のセクションはコントロール サーフェスで、センサー ドライバーがデバイスを認識できるかどうかを確認します。 2 番目のセクションは送信面です。 media-ctl -p を使用して、センサー、CSI 受信機、および後続のエンティティ間の接続を表示します。 3 番目のセグメントは、アプリケーションによって開かれたノードが予期されたパスに属し、選択された形式をサポートしていることを確認する画像出力です。

## 保存したフレームを使用して範囲を絞り込む

まず、低解像度またはセンサーの公開モードでフレームをキャプチャし、実際のサイズ、ピクセル形式、およびバイト数を記録します。ベイヤーの生データを取得した場合、通常の画像ビューアでは正しい色が直接得られません。ドライバーが偶数フレームを受信できない場合は、まずクロックとリンク構成をチェックします。

## 自動露出を再度オンにします

固定照明で静止写真を撮影し、明るさ、色、反転方向を確認してから、元のプロジェクトの露出制御に接続し直します。センサー認識、安定したフレーム出力、および画質を 3 つのマイルストーンとして挙げると、BSP を交換した後に再テストする必要がある領域を特定できます。

## 収集前のメディア トポロジの記録

~~~sh
v4l2-ctl --list-devices
media-ctl -p
~~~

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Raspberry Pi カメラ ソフトウェアと接続手順](https://www.raspberrypi.com/documentation/accessories/camera-software.html)
- [V4L2 と GStreamer を使用した再現可能なカメラ パイプラインの構築](https://blog.armsom.org/ja/articles/005-v4l2-gstreamer-camera-pipeline/)

## 関連する記事

- [Orange Pi と ArmSoM で共用する CSI カメラの調達仕様を決める](/ja/articles/orange-pi-csi-sensor-purchase-list/)
- [Orange Pi の 2 台のカメラが同じ瞬間を撮っているか測る](/ja/articles/orange-pi-two-camera-time-pairing/)
