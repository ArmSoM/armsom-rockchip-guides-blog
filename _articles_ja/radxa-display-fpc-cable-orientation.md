---
title: Radxa の DSI ケーブルで両端の FPC 接点の向きを確かめる
description: DSI ともマークされている FPC ケーブルは、ピッチ、ピン番号、接触面、電源配置が異なる場合があります。
excerpt: DSI ともマークされている FPC ケーブルは、ピッチ、ピン番号、接触面、電源配置が異なる場合があります。 ROCK 5 シリーズと ArmSoM キャリア ボードにはそれぞれインターフェイス定義があります。交換用スクリーンを購入する前に、まずコネクタとケーブルの両端の接触方向からピン 1 がどのようにパネルに到達するかを推測してください。
translation_key: radxa-display-fpc-cable-orientation
slug: radxa-display-fpc-cable-orientation
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- CM5
tags:
- Radxa
- CM5
- RK3576
image: /assets/rk3576/cm5.webp
---

ROCK 5 シリーズと ArmSoM キャリア ボードにはそれぞれインターフェイス定義があります。交換用スクリーンを購入する前に、まずコネクタとケーブルの両端の接触方向からピン 1 がどのようにパネルに到達するかを推測してください。

## 図面の両端から線を追いかけます

マザーボードとスクリーンのコネクタ図で、ピン 1、コンタクトの側面、および挿入方向にマークを付けます。ケーブルを折り畳んだ後、アース線、電源線、およびデータ線のペアをそれぞれ追跡し、実際の対応関係を確認します。青い補強片が上か下かを判断するだけで間違いやすいです。

## 電源と制御を確認してください

データ チャネルの隣に、パネルのロジック電圧、バックライト電源、イネーブル ピンとリセット ピンをリストします。高速ペアが一致しても、電力定義の競合によりハードウェアが損傷する可能性があります。ソフトウェアデバッグに入る前に、電源を切った状態で回路を確認し、各マニュアルを参照して正しいことを確認してください。

## 転送可能な図を作成する

組み立て後、両端の方向を写真に撮り、ケーブルの型式、長さ、スクリーン材質番号をメモしてください。保守説明書には「コネクタ側から見た図」と記載されており、ケーブル交換時に起こりがちな見方の誤解を解消できます。

## ボードの技術資料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-cm5) · [CM5 · 製品ページ](https://www.armsom.org/cm5)
- [Radxa ROCK 5B シリーズ ハードウェア インターフェイス](https://docs.radxa.com/en/rock5/rock5b/hardware-design/hardware-interface)
- [DRM KMS の多表示はRockchip RK3588 および RK3576 で持ち上がります](https://blog.armsom.org/ja/articles/007-drm-kms-multi-display/)

## 関連する記事

- [Raspberry Pi CM4 用キャリアボードの DSI 画面は ArmSoM CM5 で使えるか](/ja/articles/pi-cm4-carrier-dsi-audit/)
- [Orange Pi と ArmSoM で共用する CSI カメラの調達仕様を決める](/ja/articles/orange-pi-csi-sensor-purchase-list/)
