---
title: ArmSoM P2 Pro の録音ずれを二つの音で測る方法
description: 録音開始時に 50 ms ずれ、1 分後にさらに 3 ms ずれたとします。二つの共通音の間隔を測ると、開始時の固定オフセットを除いて比較できます。
excerpt: 録音開始時に 50 ms ずれ、1 分後にさらに 3 ms ずれたとします。二つの共通音の間隔を測ると、開始時の固定オフセットを除いて比較できます。
translation_key: p2-pro-audio-clock-drift-two-markers
slug: p2-pro-audio-clock-drift-two-markers
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- P2 Pro
- RK3308
- ALSA
image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image: /assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp
social_image_alt: 最初の音をそろえると二つ目の音までに B が 144 フレーム多く記録しています。
---

## 二つの短い音を録音する

P2 Pro の入力経路を A、独立した USB 録音機を B とし、どちらも 48 kHz にします。マイクと音源を固定し、約 1 分間隔で短い音を鳴らします。両波形の立ち上がりを同じ基準で記録します。ステレオの左右を合わせて 1 フレームです。

## 各録音で先に引き算する

例では A の位置が 4,800 と 2,884,800、B が 7,200 と 2,887,344 フレームです。開始位置の差は 2,400 フレームです。それぞれの区間長を比較すると B が 144 フレーム多く、48 kHz 換算で 3 ms、A を基準にすると +50 ppm です。

![最初の音をそろえると二つ目の音までに B が 144 フレーム多く記録しています。](/assets/engineering-notes-e-20261214/p2-pro-audio-clock-drift-two-markers-en.webp)

*最初の音をそろえると二つ目の音までに B が 144 フレーム多く記録しています。*

```python
rate = 48_000
a = 2_884_800 - 4_800
b = 2_887_344 - 7_200
delta = b - a
print(delta)                    # 144
print(delta * 1_000 / rate)     # 3.0 ms
print(delta * 1_000_000 / a)    # 50.0 ppm
```

## 中間にも目印を加える

最初をそろえた後、30 秒付近の差が約 72 フレームなら一定のドリフトと整合します。急にずれた場合は ALSA の `xrun`、データ欠落、再接続の時刻を確認します。先頭合わせで補正できるのは固定分です。

+50 ppm が続けば 10 分間で初期ずれに加えて 30 ms の差が生じます。10 分の録音でも測定し、短い区間の予測が実際の収録に当てはまるかを確認します。

**USB の発振器が速いと断定できますか？**

分かるのは相対的なフレーム数の差です。PipeWire がリサンプリングしている可能性があります。入力経路、変換、基準時刻を確認してから判断します。

## 技術資料と関連記事

- [ArmSoM P2 Pro · 製品情報](https://www.armsom.org/p2pro) · [ハードウェア資料](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM P2 Pro:マイクキャプチャ、音声インタラクション、ネットワークオーディオ](/ja/articles/p2pro-voice-audio-applications/)
- [ALSA · PCM](https://www.alsa-project.org/alsa-doc/alsa-lib/pcm.html)
- [PipeWire · Clock and resampling](https://docs.pipewire.org/page_man_pipewire-props_7.html)
