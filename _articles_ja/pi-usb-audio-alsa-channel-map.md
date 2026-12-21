---
title: Raspberry Pi の USB マイクアレイを ArmSoM に移した後でチャンネル順を確かめる
description: オーディオ プログラムが WAV を正常に記録した場合、それはデータが入力されたことを意味するだけです。
excerpt: オーディオ プログラムが WAV を正常に記録した場合、それはデータが入力されたことを意味するだけです。会議端末と音源定位の場合、チャネル順序、サンプリング レート、ゲインは後続のアルゴリズムに影響します。 Raspberry Pi プロジェクトを移植する場合は、ノイズ リダクションや自動ゲインを有効にする前に、元のマルチチャンネル サンプルを保存する必要があります。
translation_key: pi-usb-audio-alsa-channel-map
slug: pi-usb-audio-alsa-channel-map
lang: ja
date: '2026-12-03'
author: ArmSoM
category: media
products:
- Sige7
tags:
- Raspberry Pi
- Sige7
- RK3588
image: /assets/rk3588/sige7.webp
---

会議端末と音源定位の場合、チャネル順序、サンプリング レート、ゲインは後続のアルゴリズムに影響します。 Raspberry Pi プロジェクトを移植する場合は、ノイズ リダクションや自動ゲインを有効にする前に、元のマルチチャンネル サンプルを保存する必要があります。

## 固定サンプリング条件

arecord -l を使用して取得デバイスを見つけ、サウンド カードで実際にサポートされているフォーマット、チャネル数、サンプリング レートに従って短いサンプルを記録します。明確なデバイス名を優先し、ハードウェアでサポートされているパラメータを記録します。自動フォーマット変換により、見かけ上の構成とハードウェア側の実際のフォーマットが異なる場合があります。

## マイクごとのキャリブレーション

印刷位置に従ってマイクに番号を付け、間に短い休止を置き、同じ距離で順番に番号をそっと読み上げます。マルチチャンネル波形を並べて表示し、各期間でどのチャンネルが最大振幅を持つかを記録します。アレイにクロストークがあるのは正常です。鍵となるのは、主な応答の位置が一貫しているかどうかです。

## マッピングをアルゴリズムに任せる

物理的な位置、ALSA チャネル インデックス、ゲイン、およびボードのバージョンを構成に書き込みます。同じ方向推定アルゴリズムのセットを使用してボードを変更した後にミラーリング結果が表示される場合は、まずこのキャリブレーション オーディオを使用してチャネル マッピングを確認し、次にアルゴリズムを再トレーニングまたは調整します。

## 録音ハードウェアと利用可能な PCM 名のリストを表示します

~~~sh
arecord -l
arecord -L
~~~

## ボードの技術資料

![ArmSoM Sige7](/assets/rk3588/sige7.webp)

- [ArmSoM Sige7 · ハードウェアとインターフェースの手引き](https://docs.armsom.org/ja/armsom-sige7) · [Sige7 · 製品ページ](https://www.armsom.org/sige7)
- [ALSA プロジェクト コマンド ライン オーディオ ツール](https://github.com/alsa-project/alsa-utils)
- [Raspberry Pi ハードウェアとシステム構成](https://www.raspberrypi.com/documentation/computers/configuration.html)

## 関連する記事

- [Orange Pi で Bluetooth ヘッドセットのマイクを使うと音質が変わる理由](/ja/articles/orange-pi-bluetooth-audio-profile-switch/)
- [会議端末に NanoPC-T6 と ArmSoM Sige7 を選ぶ際の映像・音声経路の確認](/ja/articles/friendlyelec-nanopc-t6-meeting-terminal/)
