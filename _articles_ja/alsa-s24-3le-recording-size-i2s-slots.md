---
title: 同じ 10 秒の 24 ビット PCM 録音で 960,000 バイトの差が出る理由
description: RK3308 オーディオボードで、有効ビット数、ALSA の格納幅、I²S のスロット幅を切り分けます。
excerpt: RK3308 オーディオボードで、有効ビット数、ALSA の格納幅、I²S のスロット幅を切り分けます。
translation_key: alsa-s24-3le-recording-size-i2s-slots
slug: alsa-s24-3le-recording-size-i2s-slots
lang: ja
date: '2026-12-08'
last_modified_at: '2026-12-10'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- RK3308
- ALSA
- I2S
image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image: /assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp
social_image_alt: 48 kHz ステレオを 10 秒録音した場合の容量はサンプルの格納幅で決まります。
---

## ファイル形式を固定する

48 kHz、ステレオ、ちょうど 10 秒、ヘッダーなしのインターリーブ PCM を考えます。各チャンネルは 480,000 サンプルです。ALSA の S24_3LE は一サンプルを 3 バイトに詰め、S24_LE は 24 の有効ビットを 4 バイト容器に格納します。音声の有効精度はどちらも同じにできます。

## バイト数とクロックを別々に計算する

密に詰めると 2,880,000 バイト、4 バイト容器なら 3,840,000 バイトです。一方、物理フレームが 32 ビットの二スロットなら LRCLK が 48 kHz のとき BCLK は 3.072 MHz です。アプリ側のパッキングの変化だけでは端子のクロックは決まりません。

![48 kHz ステレオを 10 秒録音した場合の容量はサンプルの格納幅で決まります。](/assets/engineering-notes-d-20261208/alsa-s24-3le-recording-size-i2s-slots-en.webp)

*48 kHz ステレオを 10 秒録音した場合の容量はサンプルの格納幅で決まります。*

```text
48000 × 2 × 10 = 960000 samples
S24_3LE     960000 × 3 B = 2880000 B
S24_LE      960000 × 4 B = 3840000 B
BCLK        48000 × 2 slots × 32 bits = 3072000 Hz
```

## P2 Pro の録音で照合する

実際の PCM デバイスと交渉結果の形式、チャンネル数、レートを記録します。ALSA プラグインが途中で変換する場合があります。WAV を比較するときはコンテナ分も考慮します。長さまで違う場合はフレーム数やオーバーランも確認し、読み出し側の刻みを決めます。

ハードウェアキャプチャーを開いた状態で、該当する `/proc/asound/card*/pcm*c/sub*/hw_params` を読み、アプリ要求と比較します。カードとサブストリームを特定してから読みます。閉じた後では当該録音の設定は得られません。

**1 秒のサンプルで録音スクリプトを確かめるには？**

48 kHz、ステレオでちょうど 48,000 フレームを生 PCM として保存します。各チャンネルのサンプルが 3 バイトなら 288,000 バイト、4 バイト容器なら 384,000 バイトです。WAV の場合は data チャンクの長さを比較します。

## 技術資料と関連記事

- [ALSA · PCM formats](https://www.alsa-project.org/alsa-doc/alsa-lib/group___p_c_m.html)
- [ASoC · Digital audio interfaces](https://docs.kernel.org/sound/soc/dai.html)
- [ArmSoM · P2 Pro](https://docs.armsom.org/armsom-p2pro)
- [Linux · ALSA proc files](https://docs.kernel.org/sound/designs/procfile.html)
- [RK730時計とオーディオパス:PLL、I2S、サイドトーン、I2C](/ja/articles/rk730-clocks-audio-i2c/)
