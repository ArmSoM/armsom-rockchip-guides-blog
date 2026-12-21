---
title: Raspberry Pi の 40 ピン HAT を ArmSoM に載せる前に測る 4 か所
description: すでにリレー、オーディオ、または小型画面の HAT があり、それを新しいシングルボード コンピュータに移行したい場合は、まず機械的問題と電気的問題を分離する必要があります。
excerpt: すでにリレー、オーディオ、または小型画面の HAT があり、それを新しいシングルボード コンピュータに移行したい場合は、まず機械的問題と電気的問題を分離する必要があります。 40 ピンのコネクタも同様に見えるため、確認する価値があります。 Raspberry Pi とターゲット ボードの図面を比較すると、実際の検証は、一定の縮尺で印刷された上面図から始めることができます。
translation_key: pi-hat-standoff-pin-clearance
slug: pi-hat-standoff-pin-clearance
lang: ja
date: '2026-12-03'
author: ArmSoM
category: hardware
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

40 ピンのコネクタも同様に見えるため、確認する価値があります。 Raspberry Pi とターゲット ボードの図面を比較すると、実際の検証は、一定の縮尺で印刷された上面図から始めることができます。

## 設置後のスペースを測る

ピン ヘッダーの最初のピン、固定穴、最上位の USB またはネットワーク ポート シェル、および拡張ボードの底部のはんだ接合の位置にマークを付けます。アイソレーションカラムを取り付けた後、クリアランスを測定します。基板間に金属シールドやラジエーターがある場合は、締め付け時に溶接端が押されないか注意してください。

## 信号名でピンを確認する

項目チェック 5 V、3.3 V、グランド、I²C、SPI、および割り込み。独立した電源を備えた HAT の場合、2 つの電源を同時に接続する場合は、設計について特別な確認を行う必要があります。次に、元の Raspberry Pi オーバーレイによって有効になっているデバイスのターゲット イメージにドライバーがあるかどうかを確認します。

## 購入できる結論を書いてください

「直接取り付け可能」、「ピンヘッダの拡張または転送が必要」、「基板の変更が必要」、および対応する理由を記録します。マシンの認定後は、電源投入テストやビジネス テストを実行できるため、元々インストールできない HAT 用のソフトウェアの移植に費やす時間と時間を節約できます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Raspberry Pi ハードウェアと GPIO のドキュメント](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [RK3576およびRK3588のGPIO I2CおよびSPIのための装置木の上敷](https://blog.armsom.org/ja/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Raspberry Pi の公式 GPIO ドキュメントのソース ファイル](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## 関連する記事

- [Radxa の DSI ケーブルで両端の FPC 接点の向きを確かめる](/ja/articles/radxa-display-fpc-cable-orientation/)
- [Orange Pi 対応のヒートシンクがケース内で SSD と干渉する理由](/ja/articles/orange-pi-heatsink-case-clearance/)
