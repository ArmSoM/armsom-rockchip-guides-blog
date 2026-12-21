---
title: Orange Pi で HDMI だけ音が出るとき Linux の音声経路を調べる
description: HDMI オーディオは、多くの場合、オンボード アナログ出力とは異なるサウンド カードまたはポートです。
excerpt: HDMI オーディオは、多くの場合、オンボード アナログ出力とは異なるサウンド カードまたはポートです。プレーヤーが音を出せるからといって、その音がヘッドフォンジャックに送られるわけではありません。 Orange Pi または ArmSoM のオンサイト端末のトラブルシューティングを行う場合は、まずターゲット ボードに対応するアナログ出力があることを確認してから、デフォルトの再生パスを記録する必要があります。
translation_key: orange-pi-hdmi-analog-audio-routing
slug: orange-pi-hdmi-analog-audio-routing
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

プレーヤーが音を出せるからといって、その音がヘッドフォンジャックに送られるわけではありません。 Orange Pi または ArmSoM のオンサイト端末のトラブルシューティングを行う場合は、まずターゲット ボードに対応するアナログ出力があることを確認してから、デフォルトの再生パスを記録する必要があります。

## アプリケーションが実際に使用するポートを特定します。

ハードウェア PCM のインベントリを作成するには、aplay -l を使用します。システムが PipeWire を使用している場合は、wpctl status でデフォルトのデバイスとアプリケーションのフロー方向を確認してください。 ALSA ハードウェアへの直接アクセスとデスクトップ オーディオ サービス経由の再生では異なる結果が生じる可能性があるため、テストにどのパスを使用するかを必ず決定してください。

## ハードウェアと戦略を個別にテストする

既知のテストトーンを小音量で使用して HDMI 出力とアナログ出力を個別に指定し、ミックス スイッチ、ジャック検出、音量を確認します。指定したポートにサウンドがあるにもかかわらず、デフォルトの再生がサイレントである場合は、デフォルトのルーティングまたはアプリケーション構成を調整する必要があります。両方のハードウェア パスに障害が発生した場合は、ドライバーとイメージを再度確認してください。

## 出荷前のホットスワップ

起動時に HDMI を接続し、実行後に HDMI を取り外し、ヘッドフォンを接続してから再度取り外します。現場担当者がモニターに接続したときにスピーカーが突然無音になるのを避けるために、特に無人広告画面の場合は、必要な出力優先順位を文書化してください。

## サウンド カードとデスクトップ オーディオ ルーティングを表示する

~~~sh
aplay -l
wpctl status
~~~

wpctl は、PipeWire および WirePlumber を使用するシステムに適しています。

## ボードの技術資料

![ArmSoM Sige5](/assets/rk3576/sige5.webp)

- [ArmSoM Sige5 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige5) · [Sige5 · 製品ページ](https://www.armsom.org/sige5)
- [ALSA プロジェクト コマンド ライン オーディオ ツール](https://github.com/alsa-project/alsa-utils)
- [Orange Pi 5 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5.conf)

## 関連する記事

- [Orange Pi で Bluetooth ヘッドセットのマイクを使うと音質が変わる理由](/ja/articles/orange-pi-bluetooth-audio-profile-switch/)
- [会議端末に NanoPC-T6 と ArmSoM Sige7 を選ぶ際の映像・音声経路の確認](/ja/articles/friendlyelec-nanopc-t6-meeting-terminal/)
