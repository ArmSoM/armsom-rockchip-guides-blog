---
title: センサーはどの I²C バスにあるか。sysfs でキャリア基板の MUX をたどる
description: channel と mux_device のリンクから Linux のアダプターと物理配線を対応付ける。
excerpt: channel と mux_device のリンクから Linux のアダプターと物理配線を対応付ける。
translation_key: som-i2c-mux-logical-bus-map
slug: som-i2c-mux-logical-bus-map
lang: ja
date: '2026-12-08'
author: ArmSoM Editorial
category: interfaces
products: []
tags:
- I2C
- sysfs
- SoM
image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp
social_image: /assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map-share.webp
social_image_alt: 親バス、アドレス 0x71 の MUX、チャネル 1 の論理アダプターの関係
---

MUX で分離されたチャネルなら二つのセンサーで同じアドレスを使えます。Linux は各枝を論理アダプターとして公開します。イメージ更新後に番号だけが変わる場合があります。

## 親バスとチャネルから調べる

例の 7-0071 はアダプター 7 のアドレス 0x71 を示します。channel-1 のリンク先が i2c-73 なら、動作中のカーネルがチャネル 1 にアダプター 73 を割り当てています。実機の番号に読み替えてください。

```bash
cd /sys/bus/i2c/devices
readlink -f 7-0071/channel-1
readlink -f i2c-73/mux_device
ls -d 73-0048
```

![親バス、アドレス 0x71 の MUX、チャネル 1 の論理アダプターの関係](/assets/engineering-notes-20261208/som-i2c-mux-logical-bus-map.webp)

## 子アダプターから逆引きする

子側の mux_device が同じ MUX を指すことを確認します。次に 73-0048 など登録済みクライアントを探します。ディレクトリーがない場合には、デバイスがまだ記述・登録されていない可能性もあります。

「コネクター Jx → MUX 0x71 のチャネル 1 → クライアント 0x48」と記録できます。次のイメージで i2c-73 が i2c-82 に変わっても同じ配線を追えます。Jx は回路図の実番号に置き換えます。

## 配線図に戻せる形で記録する

基板リビジョン、親コントローラー、MUX アドレス、チャネル、コネクター、センサーアドレスを控えます。同じ電気区間では二つの 0x48 は衝突します。ドライバーが管理する MUX は手動で切り替えず、まずカーネルの接続情報を読みます。

## 技術資料と関連記事

- [Linux kernel · I²C Sysfs](https://docs.kernel.org/i2c/i2c-sysfs.html)
- [Rockchip I2C: コントローラーのフロー、タイミング、DTS および NACK/タイムアウトのデバッグ](/ja/articles/071-rockchip-i2c/)
