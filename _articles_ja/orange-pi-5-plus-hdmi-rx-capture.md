---
title: Orange Pi 5 Plus の HDMI 入力に映像ソースを接続する
description: 開発ボードのHDMI出力にノートPCを接続すると両端が送信しているので当然キャプチャ画像は生成されません。
excerpt: 開発ボードのHDMI出力にノートPCを接続すると両端が送信しているので当然キャプチャ画像は生成されません。 Orange Pi 5 Plus を会議キャプチャに使用する場合、最初のステップはボード図から HDMI 入力を特定することです。別の Rockchip ボードに切り替える場合は、そのモデルが実際に受信機に接続されているかどうかも確認する必要があります。
translation_key: orange-pi-5-plus-hdmi-rx-capture
slug: orange-pi-5-plus-hdmi-rx-capture
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Orange Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

Orange Pi 5 Plus を会議キャプチャに使用する場合、最初のステップはボード図から HDMI 入力を特定することです。別の Rockchip ボードに切り替える場合は、そのモデルが実際に受信機に接続されているかどうかも確認する必要があります。

## 制御可能な信号源から開始

固定のタイミングシーケンスを出力できるテストソースを独自に選択し、まず通常のモニターを使用してケーブルと信号を確認します。次に、開発ボードの RX ポートを接続し、ターゲット イメージが取得デバイスを列挙しているかどうか、およびドライバーによって報告された入力タイミングを確認します。収集ノード番号はシステムにより異なる場合があります。

## 受信エンドロックからアプリケーションフレームアウトまで

まず受信側のロック入力を確認し、次にドライバーがサポートする取得フォーマットを選択して、少数のフレームを保存します。ソースが 4K を出力し、アプリケーションが 1080p を必要とする場合、スケーリングがどこで発生するかを理解する必要があります。コンテンツが保護された商用信号の場合は、準拠した認定再生機器を使用し、エンジニアリング テストには独自のテスト チャートを使用してください。

## 現場で記録すべきこと

ソースデバイス、出力モード、ライン長、ドライバ検出結果、アプリケーション取得フォーマットを保持します。会議室のラップトップを交換した後に黒い画面が表示された場合は、ソース切り替えモード、受信機のロックの喪失、およびアプリケーション構成の変更を区別できます。

## HDMI 取得で最初に 3 つの状態を確認

| ステージ | 証拠 | 次のステップ |
| --- | --- | --- |
| 信号源出力 | 参考表示テストチャート | 受信側は正しい RX ポートを選択します |
| 受信機ロック | ドライバー識別入力タイミング | サポートされているコレクション形式を選択してください |
| アプリケーション取得フレーム | テストチャートを保存できます | スケーリングまたはエンコーディングを追加する |

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [Orange Pi 5 Plus 公式ボードレベル構成](https://github.com/orangepi-xunlong/orangepi-build/blob/next/external/config/boards/orangepi5plus.conf)
- [CameraHAL3 でRockchip HDMI: RK628D ブリッジング、構成、デバッグ](https://blog.armsom.org/ja/articles/069-rockchip-hdmi-in-camerahal3/)
- [Orange Pi 5 Plus のボード レベルのデバイス ツリー](https://github.com/orangepi-xunlong/linux-orangepi/blob/orange-pi-6.1-rk35xx/arch/arm64/boot/dts/rockchip/rk3588-orangepi-5-plus.dts)

## 関連する記事

- [会議端末に NanoPC-T6 と ArmSoM Sige7 を選ぶ際の映像・音声経路の確認](/ja/articles/friendlyelec-nanopc-t6-meeting-terminal/)
- [Rockchip Android で音声だけ再生されるときに MediaCodec の出力を追う](/ja/articles/rockchip-android-mediacodec-output-surface/)
