---
title: Raspberry Pi の BCM 番号を ArmSoM の GPIO に対応させる
description: 「GPIO17 に接続されたボタン」は、Raspberry Pi プロジェクトの BCM 番号を指す場合がありますが、配線図ではピン ヘッダーのピン 17 として表示される場合があります。
excerpt: 「GPIO17 に接続されたボタン」は、Raspberry Pi プロジェクトの BCM 番号を指す場合がありますが、配線図ではピン ヘッダーのピン 17 として表示される場合があります。ボード間で移植する場合は、最初に元の配線を物理ピンと信号名として書き込み、次に新しいボードのコントローラーと行オフセットを確認します。そうしないと、ソフトウェアが実行できても別の回線で動作する可能性があります。
translation_key: pi-bcm-to-gpiochip-line
slug: pi-bcm-to-gpiochip-line
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

ボード間で移植する場合は、最初に元の配線を物理ピンと信号名として書き込み、次に新しいボードのコントローラーと行オフセットを確認します。そうしないと、ソフトウェアが実行できても別の回線で動作する可能性があります。

## 入力信号を使用して最初の検証を実行します

文書で利用可能であることが確認されている共通入力ピンを選択し、ロジック電圧、接地線、プルアップとプルダウンをチェックします。まず gpioinfo を使用してコントローラーのラベル、占有者、および行の情報を表示し、次にシステムにインストールされている libgpiod のバージョンに応じてボタンのステータスを読み取ります。ピンを見つけるために探索出力を使用しないでください。

## 2 つの測定値を使用して実効レベルを特定します

ボタンを離したときと押したときのレベルをそれぞれ記録します。解放が 1、押下が 0 であると仮定すると、アプリケーション構成でアクティブ Low をマークする必要があります。両方の時間が 1 の場合は、まず回路、端子の多重化、抵抗を確認し、次にプログラムのエッジ トリガーを調整します。

## 保守担当者に複製を許可する

プラグの向き、物理ピン、GPIO コントローラーのラベル、行オフセット、および有効なレベルを配線テーブルに配置します。カーネルをアップグレードした後、プログラムに gpiochip シリアル番号を書き込まないように、ラベルに従って列挙シーケンスを再確認してください。

## GPIO ツールのバージョンとピンの占有を確認する

~~~sh
gpiodetect
gpioinfo --version
gpioinfo --help
~~~

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Raspberry Pi ハードウェアと GPIO のドキュメント](https://www.raspberrypi.com/documentation/computers/raspberry-pi.html)
- [RK3576およびRK3588のGPIO I2CおよびSPIのための装置木の上敷](https://blog.armsom.org/ja/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Raspberry Pi の公式 GPIO ドキュメントのソース ファイル](https://github.com/raspberrypi/documentation/blob/master/documentation/asciidoc/computers/raspberry-pi/gpio-on-raspberry-pi.adoc)

## 関連する記事

- [Raspberry Pi の 40 ピン HAT を ArmSoM に載せる前に測る 4 か所](/ja/articles/pi-hat-standoff-pin-clearance/)
- [Radxa の 40 ピンヘッダーで SPI と UART を同時に使うと競合する理由](/ja/articles/radxa-header-pinmux-spi-uart-conflict/)
