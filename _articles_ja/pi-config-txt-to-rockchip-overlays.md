---
title: Raspberry Pi の config.txt にある dtoverlay を Rockchip Linux に移す
description: 元のプロジェクトでは、config.txt に行を追加することでシリアル ポートが使用できるようになります。
excerpt: 元のプロジェクトでは、config.txt に行を追加することでシリアル ポートが使用できるようになります。 Rockchip に切り替えた後、最も保存する価値があるのは、その構成行によって表現されるハードウェアの意図です。まず、周辺機器がどのグループのピンに接続されているか、どのコントローラと電気パラメータが必要かを判断し、次にターゲット イメージ ロード デバイス ツリーのエントリを確認します。
translation_key: pi-config-txt-to-rockchip-overlays
slug: pi-config-txt-to-rockchip-overlays
lang: ja
date: '2026-12-03'
author: ArmSoM
category: interfaces
products:
- Sige5
tags:
- Raspberry Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

Rockchip に切り替えた後、最も保存する価値があるのは、その構成行によって表現されるハードウェアの意図です。まず、周辺機器がどのグループのピンに接続されているか、どのコントローラと電気パラメータが必要かを判断し、次にターゲット イメージ ロード デバイス ツリーのエントリを確認します。

## シリアルポートの構成を見てみましょう

Raspberry Pi 側で使用される物理ピン、ボーレート、および RTS/CTS が必要かどうかをメモします。 Sige5 ピン テーブルをチェックしてターゲット UART を見つけ、同じピンのセットがデバッグ コンソールまたは他のペリフェラルによって占有されているかどうかを確認します。 Raspberry Pi のオーバーレイ名は、対応するファームウェアとベース デバイス ツリー内でのみ意味を持ちます。

## 実行結果を確認する

変更前の起動設定を保存し、再起動後にカーネルが認識するシリアルポートと起動ログを確認してください。デバイス ノードが表示されたら、レベル マッチングを備えた USB シリアル ポート アダプタを使用して短い既知のテキストを送信し、送信方向と受信方向の両方を確認します。ログ出力だけでは、両方向が正常であることを証明することはできません。

## 違いをボードレベルの構成に限定する

アプリケーションは構成ファイルからシリアル ポート デバイス名を読み取り、2 つのボードがメッセージ解析とビジネス ロジックを共有できるようにします。ポート、ピン、オーバーレイの対応するテーブルは納品時に保持されます。このレイヤーを確認する必要があるのは、画像を変更した後だけです。

## 再起動後、デバイスツリーのボードタイプを確認してください

~~~sh
tr -d '\0' < /proc/device-tree/model
printf '\n'
cat /proc/cmdline
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Raspberry Pi ハードウェアとシステム構成](https://www.raspberrypi.com/documentation/computers/configuration.html)
- [RK3576およびRK3588のGPIO I2CおよびSPIのための装置木の上敷](https://blog.armsom.org/ja/articles/004-device-tree-overlays-gpio-i2c-spi/)
- [Raspberry Pi の config.txt リファレンス](https://www.raspberrypi.com/documentation/computers/config_txt.html)

## 関連する記事

- [Radxa rsetup で有効にしたハードウェア設定を ArmSoM で再現する](/ja/articles/radxa-rsetup-overlay-equivalent/)
- [Radxa の 40 ピンヘッダーで SPI と UART を同時に使うと競合する理由](/ja/articles/radxa-header-pinmux-spi-uart-conflict/)
