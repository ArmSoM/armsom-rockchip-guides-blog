---
title: 無音区間でノイズが大きくなるときの Rockchip VQE の AGC 評価
description: P2 Pro の音声試作機で話の合間にファンの音が目立つ場合、同じ録音を使って自動ゲインの影響を比較します。
excerpt: P2 Pro の音声試作機で話の合間にファンの音が目立つ場合、同じ録音を使って自動ゲインの影響を比較します。
translation_key: rockchip-vqe-agc-noise-speech-test
slug: rockchip-vqe-agc-noise-speech-test
lang: ja
date: '2026-12-18'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- VQE
- AGC
- Audio
image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image: /assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp
social_image_alt: 三つの固定区間で近距離の声、休止中のノイズ、小声を比べます。
---

## すべての処理に同じ音源を使う

マイク位置、ファン回転数、アナログゲインを固定します。0〜2 秒は近距離の声、2〜4 秒は発話なし、4〜6 秒は小声を録音し、入力のクリップを確認します。SDK に VQE があれば、ノイズ抑制とエコー除去の条件をそろえてオフライン処理します。

## 最大ゲインだけを変える

raw.wav を残し、現行設定で agc-a.wav を出力します。比較用に `max_gain` を 3 dB 下げて agc-b.wav を作ります。処理遅延を合わせ、書き出し時の正規化を無効にします。下のコマンドで休止区間の RMS とピークを確認し、小声の区間でも比較します。

```bash
for f in raw.wav agc-a.wav agc-b.wav; do
    printf '%s\n' "$f"
    ffmpeg -hide_banner -nostats -i "$f" \
      -af 'atrim=start=2:end=4,astats=reset=0' \
      -f null -
done
```

![三つの固定区間で近距離の声、休止中のノイズ、小声を比べます。](/assets/fae-engineering-20261218/rockchip-vqe-agc-noise-speech-test-en.webp)

*三つの固定区間で近距離の声、休止中のノイズ、小声を比べます。*

## 小声の聞き取りやすさも確認する

ノイズと一緒に語頭が消える場合は上限を戻し、ゲートしきい値 `fRth0` と伸張区間の境界 `fRth1` を個別に確認します。語尾だけで音量が変わるなら、しきい値を固定して時間設定を一つずつ変えます。

休止中の RMS が −48 から −51 dBFS、小声が −32 から −35 dBFS に下がっても、差は 16 dB のままです。ノイズの数値だけでは明瞭度の改善を判断できません。

**`max_peak` で過大入力を防げますか？**

ソフト制限なので瞬間的に超える場合があります。元波形の頭打ちを確認し、入力と処理に余裕を持たせます。

## 技術資料と関連記事

- Rockchip · Voice Quality Enhancement (VQE) V2.0.1 · RK-KF-SF-958 · p. 6, 31–33
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro ハードウェア資料](https://docs.armsom.org/armsom-p2pro)
- [Rockchip VQE:モジュール、インターフェイスおよび完全な変数](/ja/articles/178-rockchip-audio-vqe/)
- [FFmpeg · astats](https://ffmpeg.org/ffmpeg-filters.html#astats)
