---
title: Orange Pi で Bluetooth ヘッドセットのマイクを使うと音質が変わる理由
description: 一対の Bluetooth ヘッドセットが音楽再生と双方向音声に使用される場合、システムは異なるオーディオ プロファイルを選択する場合があります。
excerpt: 一対の Bluetooth ヘッドセットが音楽再生と双方向音声に使用される場合、システムは異なるオーディオ プロファイルを選択する場合があります。音質の変化を確認するには、まずマイクを有効にする前後で選択されたモードを確認し、次に Orange Pi または ArmSoM 側のエンコードとオーディオ サービスを調査します。サンプリング レートを上げるだけでは、必ずしもワイヤレス リンクが変更されるわけではありません。
translation_key: orange-pi-bluetooth-audio-profile-switch
slug: orange-pi-bluetooth-audio-profile-switch
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige5
tags:
- Orange Pi
- Sige5
- RK3576
image: /assets/rk3576/sige5.webp
---

音質の変化を確認するには、まずマイクを有効にする前後で選択されたモードを確認し、次に Orange Pi または ArmSoM 側のエンコードとオーディオ サービスを調査します。サンプリング レートを上げるだけでは、必ずしもワイヤレス リンクが変更されるわけではありません。

## 制御可能な瞬間に変化を起こさせましょう

まずローカルの音楽のみを再生し、出力デバイスと選択したプロファイルをメモしてから、マイクを必要とするプログラムを開始します。高品質の一方通行再生から通話モードに切り替わるかどうかを確認します。音質の変更がスイッチと同期している場合は、ヘッドセットとローカル オーディオ スタックでサポートされている構成を引き続き確認してください。

## 他の 2 つのパスを除外します

有線または USB オーディオ デバイスを使用して同じ録音と再生のテストを実行し、アプリケーションが独自にサンプル レートを下げるかどうかを確認します。ワイヤレス側のみで断続的なポップ音が発生する場合は、無線周波数の干渉、距離、再生バッファリングを確認してください。持続的な帯域の狭まりと断続的なスタッタリングは別々に記録する必要があります。

## 目的に応じてお届けします

BGM 端末は固定再生パスを使用できます。双方向音声を必要とする端末は、実際の通話モードで音声の明瞭さ、エコー、遅延を確認する必要があります。販売後の再生を容易にするために、サポートされているヘッドフォンのモデルとモードを明確に記載してください。

## PipeWire がインストールされているシステムでヘッドセットの接続ステータスを確認します

~~~sh
wpctl status
bluetoothctl show
~~~

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [Orange Pi 5B 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5b.conf)
- [BlueZ 公式 Bluetooth プロトコル スタック](https://github.com/bluez/bluez)

## 関連する記事

- [Raspberry Pi の USB マイクアレイを ArmSoM に移した後でチャンネル順を確かめる](/ja/articles/pi-usb-audio-alsa-channel-map/)
- [Orange Pi で HDMI だけ音が出るとき Linux の音声経路を調べる](/ja/articles/orange-pi-hdmi-analog-audio-routing/)
