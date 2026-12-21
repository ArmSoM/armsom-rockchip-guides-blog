---
title: Radxa の 40 ピンヘッダーで SPI と UART を同時に使うと競合する理由
description: ピンを多重化すると、同じパッドで複数の機能を実行できるようになります。
excerpt: ピンを多重化すると、同じパッドで複数の機能を実行できるようになります。ドキュメントに記載されている SPI、UART、および PWM は、各機能セットが同じ物理ピン セットで同時に動作することを意味するものではありません。 ROCK 5B ピン ヘッダーを評価する場合、またはキャリア ボードを ArmSoM に置き換える場合は、プロジェクト全体のリソース割り当てを実行します。
translation_key: radxa-header-pinmux-spi-uart-conflict
slug: radxa-header-pinmux-spi-uart-conflict
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Radxa
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

ドキュメントに記載されている SPI、UART、および PWM は、各機能セットが同じ物理ピン セットで同時に動作することを意味するものではありません。 ROCK 5B ピン ヘッダーを評価する場合、またはキャリア ボードを ArmSoM に置き換える場合は、プロジェクト全体のリソース割り当てを実行します。

## ピン占有テーブルを作成する

1 行につき 1 つの物理ピンを入力し、現在の使用状況、代替機能、および実際に接続されている周辺機器をリストします。データ ラインに加えて、チップ セレクト、ハードウェア フロー制御、リセット、割り込み、およびデバッグ シリアル ポートも含める必要があります。 2 つのペリフェラルのデータ ピンは異なり、同じチップ選択または割り込みを求めて競合する可能性もあります。

## 組み合わせによる検証を開始

SPI のみを有効にし、UART のみを有効にして、それらを同時に有効にして起動ログを保存します。組み合わせが失敗した場合は、pinctrl と 2 つのバスの間のドライバー バインディングをチェックして、構成の上書き、ピンの占有、周辺機器間の電気的競合がないかどうかを確認します。 2 つの出力ラインを同時にテストしないでください。

## 実現可能な再割り当てを評価する

マニュアルに明確に記載されている別のピンのセットを優先し、次にチップ選択を変更するか、独立した拡張コントローラーの使用を検討します。各プランでは、キャリア ボードを変更するかどうかを決定する前に、ピン、電圧、ドライバー、およびシャーシ プラグの位置を再計算する必要があります。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Radxa ROCK 5B の 40 ピン コネクタの検証](https://docs.radxa.com/en/rock5/rock5b/getting-started/interface-usage/pin-40-test)
- [RK3576およびRK3588のGPIO I2CおよびSPIのための装置木の上敷](https://blog.armsom.org/ja/articles/004-device-tree-overlays-gpio-i2c-spi/)

## 関連する記事

- [Raspberry Pi の BCM 番号を ArmSoM の GPIO に対応させる](/ja/articles/pi-bcm-to-gpiochip-line/)
- [Radxa rsetup で有効にしたハードウェア設定を ArmSoM で再現する](/ja/articles/radxa-rsetup-overlay-equivalent/)
