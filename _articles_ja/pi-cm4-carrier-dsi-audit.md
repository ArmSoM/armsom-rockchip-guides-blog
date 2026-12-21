---
title: Raspberry Pi CM4 用キャリアボードの DSI 画面は ArmSoM CM5 で使えるか
description: 産業用のタッチパネルは、演算モジュールよりも交換が難しい部品です。
excerpt: 産業用のタッチパネルは、演算モジュールよりも交換が難しい部品です。Raspberry Pi CM4 用のキャリアボード、画面、フラットケーブルを流用するなら、使用中の DSI 信号を回路図上でたどり、ArmSoM CM5 のコネクターに対応付けます。試作機を注文する前に不足している信号を特定できます。
translation_key: pi-cm4-carrier-dsi-audit
slug: pi-cm4-carrier-dsi-audit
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

Raspberry Pi CM4 用のキャリアボード、画面、フラットケーブルを流用するなら、使用中の DSI 信号を回路図上でたどり、ArmSoM CM5 のコネクターに対応付けます。試作機を注文する前に不足している信号を特定できます。

## 画面からコネクタを確認する

正確なマテリアル番号、チャンネル番号、電源、リセット、画面のバックライト制御をテーブルにコピーします。キャリアボードの回路図にネットワーク名、コネクタのピン番号、モジュール側の機能を一つずつ記入していきます。ケーブルを接続できる場合でも、タッチで使用される I²C バスと割り込みピンを確認する必要があります。

## 照明を 3 つの合格項目に分ける

対象システムでパネルドライバーのバインドを確認し、単色画像で向き、色、画面端を点検してからタッチ座標を校正します。バックライトだけが点灯する場合は、パネル初期化と表示経路を調べます。静電容量式タッチが反応しても、確認できるのはタッチ側の経路だけです。

## 購入前に残しておきたいこと

検証されたキャリアボードのリビジョン番号、スクリーン素材番号、配線方向、ミラーのバージョンを記録します。サードパーティのキャリアボードが名目上 CM4 に適している場合でも、この組み合わせに従って確認する必要があります。次回画面サプライヤーを変更するときは、変更されたリンクのみを再確認できます。

## 航空会社のボードレビュー用の 4 行の記録

| 信号 | キャリアボード側の確認事項 | 設置受付 |
| --- | --- | --- |
| DSI クロックとデータ | コントローラとチャネル数 | カラーバーの安定した表示 |
| パネルの電源とリセット | 電圧と実効レベル | コールドスタート後の通常の初期化 |
| バックライト | イネーブルモードと調光モード | 明るさ調整可能、ちらつきなし |
| タッチ | I²C と割り込みピン | 四隅の座標は正しいです |

## ボードの技術資料

![ArmSoM CM5](/assets/rk3576/cm5.webp)

- [ArmSoM CM5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-cm5) · [CM5 · 製品ページ](https://www.armsom.org/cm5)
- [Raspberry Pi コンピューティング モジュールとキャリア ボードのドキュメント](https://www.raspberrypi.com/documentation/computers/compute-module.html)
- [Raspberry Pi CM4／CM5 の代替としての ArmSoM CM5：選定と移行](https://blog.armsom.org/ja/articles/cm5-raspberry-pi-cm4-cm5-alternative/)
- [Raspberry Pi公式CM表示インターフェース説明](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/compute-module/cmio-display.adoc)

## 関連する記事

- [Raspberry Pi タッチ端末の画面選び：DSI と HDMI＋USB タッチの違い](/ja/articles/pi-dsi-hdmi-field-panel-choice/)
- [Radxa の DSI ケーブルで両端の FPC 接点の向きを確かめる](/ja/articles/radxa-display-fpc-cable-orientation/)
