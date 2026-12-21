---
title: USB オーディオが認識されても無音になるときの UAC IN と OUT
description: Sige5 を Linux ホストにして再生すると、なぜ USB 機器の録音経路が動くのでしょうか。UAC の方向はホストから見て判断します。
excerpt: Sige5 を Linux ホストにして再生すると、なぜ USB 機器の録音経路が動くのでしょうか。UAC の方向はホストから見て判断します。
translation_key: linux-uac-gadget-stream-direction-silence
slug: linux-uac-gadget-stream-direction-silence
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- Sige5
tags:
- USB Audio
- UAC
- ALSA
image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image: /assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp
social_image_alt: ホストの再生時は USB 機器がデータを受信します。
---

## サンプルの行き先を追う

ホスト再生は OUT です。機器が USB から読み出してローカルの再生先へ送ります。ホスト録音は IN で、機器がマイク入力を USB に送ります。RV1126/RV1109 の Linux 4.19 の例では前者を `UAC_STREAM_RECORD` と呼びます。別の BSP では名称が異なる場合があります。

## 片方向ずつ試す

ホストで再生と録音の一覧を別々に調べ、カード番号とデバイス番号を置き換えます。48 kHz ステレオの音源を小音量で再生し、次に 5 秒間録音します。新しいファイル名を指定してください。例はステレオ録音対応が前提です。形式とチャンネル数を実機に合わせます。

```bash
aplay -l
arecord -l
aplay -D hw:1,0 probe-48k-stereo.wav
arecord -D hw:1,0 -f S16_LE -r 48000 -c 2 -d 5 -t wav uac-test.wav
```

![ホストの再生時は USB 機器がデータを受信します。](/assets/fae-engineering-20261218/linux-uac-gadget-stream-direction-silence-en.webp)

*ホストの再生時は USB 機器がデータを受信します。*

## イベントとデータを照合する

`STREAM_DIRECTION` と `STREAM_STATE` の時刻をサンプルレート、チャンネル数、ビット幅と照合します。OUT で無音なら USB からの値とスピーカー経路を確認し、IN なら USB に送る前のマイク入力を確認します。

48 kHz、ステレオ、16 ビットで 5 秒なら PCM は 960,000 バイトで、WAV ヘッダーが別に付きます。長さが正しくても全サンプルがゼロの可能性があるため、レベルと音を確認します。

**認識されれば双方向ですか？**

マイク専用機には再生先がない場合があります。両方の一覧を確認します。

## 技術資料と関連記事

- Rockchip · Linux UAC App V1.1.0 · RK-KF-YF-527 · p. 4–9, 17, 20–21
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [RockchipUSBガジェットUAC:オーディオ構成、テスト、デバイス記述子](/ja/articles/163-rockchip-usb-gadget-uac/)
- [ALSA · aplay / arecord](https://manpages.debian.org/bookworm/alsa-utils/aplay.1.en.html)
