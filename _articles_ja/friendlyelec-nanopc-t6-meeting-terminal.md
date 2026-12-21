---
title: 会議端末に NanoPC-T6 と ArmSoM Sige7 を選ぶ際の映像・音声経路の確認
description: 会議端末は多くの場合、コンピュータ画像を収集し、モニタに出力し、マイクの音を画像と合わせる必要があります。
excerpt: 会議端末は多くの場合、コンピュータ画像を収集し、モニタに出力し、マイクの音を画像と合わせる必要があります。 NanoPC-T6 および Sige7 を評価する場合は、入力、ディスプレイ、オーディオ、ネットワークを 4 つのパスに分割し、それぞれのボードのマニュアルに従ってコネクタとシステム サポートを確認します。
translation_key: friendlyelec-nanopc-t6-meeting-terminal
slug: friendlyelec-nanopc-t6-meeting-terminal
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- FriendlyELEC
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

NanoPC-T6 および Sige7 を評価する場合は、入力、ディスプレイ、オーディオ、ネットワークを 4 つのパスに分割し、それぞれのボードのマニュアルに従ってコネクタとシステム サポートを確認します。

## まず、明確な方向を示した配線図を描きます

ディスプレイ出力とビデオ入力は外観が似ている場合があり、TX、RX、および使用されるドライバーをマークする必要があります。 USB カメラには、キャプチャ解像度、USB バスの位置、マイク ソースもマークされます。ビデオが HDMI から送信され、オーディオが USB から送信される場合、2 つのクロック ドメインが形成されます。

## 拍手やスレートで同期を確認

画面内の音の出る物体を叩いて、波形のピーク値と画面に触れた瞬間の波形を比較します。最初に開始時の偏差を記録し、長いセッションの最後に繰り返します。固定スキューはバッファリングによって処理できますが、スキューの増加はクロック ドリフトに似ています。

## 最終構成の基準を設定する

コンピュータにアクセスしてから最初の画面が表示されるまでの時間、音声と映像のずれ、プラグの抜き差しと再接続、ネットワークの復旧までの時間を同じ承諾書に記入します。両方のボードが同じ一連の会議アクションを実行する場合にのみ、コネクタのレイアウトとソフトウェア スタックに基づいて、より適切なソリューションを選択できます。

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [FriendlyELEC NanoPC-T6 マニュアル](https://wiki.friendlyelec.com/wiki/index.php/NanoPC-T6)
- [CameraHAL3 でRockchip HDMI: RK628D ブリッジング、構成、デバッグ](https://blog.armsom.org/ja/articles/069-rockchip-hdmi-in-camerahal3/)

## 関連する記事

- [Orange Pi 5 Plus の HDMI 入力に映像ソースを接続する](/ja/articles/orange-pi-5-plus-hdmi-rx-capture/)
- [Raspberry Pi の USB マイクアレイを ArmSoM に移した後でチャンネル順を確かめる](/ja/articles/pi-usb-audio-alsa-channel-map/)
