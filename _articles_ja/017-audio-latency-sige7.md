---
title: 'ArmSoM Sige7 のオーディオ遅延: マーケティング数値ではなく、ALSA を測定'
description: RK3588オーディオアプライアンスのための実用的なALSAタイミングワークフロー、Raspberry PiやJetson Nanoから移行するときに明確な制限付き。
translation_key: 017-audio-latency-sige7
slug: audio-latency-sige7
date: 2026-10-14
author: ArmSoM 編集部
category: media
products:
- Sige7
tags:
- RK3588
- Sige7
- ALSA
- オーディオ
- レイテンシ
keywords: Sige7オーディオALSA、RK3588レイテンシ、ArmSoMオーディオ
lang: ja
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# ArmSoM Sige7 のオーディオ遅延: マーケティング数値ではなく、ALSA を測定

![可聴周波潜伏パイプライン](/assets/017-audio-latency.svg)

Sige7 は HDMI およびボードレベルのオーディオ パスを提供しますが、エンドツーエンドの遅延はコーデック クロック、ALSA 期間サイズ、ミキサー構成、スケジューラーの負荷、およびアプリケーション バッファーによって設定されます。 Raspberry Pi ALSA デバイス名や Jetson PulseAudio レシピは移植可能な証拠ではありません。

## ベースラインをキャプチャする {#capture-a-baseline}

```bash
aplay -l
arecord -l
arecord -D hw:0,0 -f S16_LE -r 48000 -c 2 -d 10 capture.wav
```

CPU、ディスプレイ、ネットワークのワークロード実行中の xrun、サンプルレート変換、タイムスタンプをログに記録します。インタラクティブ オーディオの場合は、電気ループバックまたは校正済みの音響設備を使用して、完全なスピーカー/マイク パスをテストします。

## プラットフォームの選択 {#choosing-the-platform}

Sige7のRK3588 CPU / GPU / NPUリソースは、メディアが豊富なアプライアンスに適していますが、Jetsonのソフトウェアの移行には、新しいオーディオとAI統合レイヤーが必要です。 CM5またはSige5を選択すると、RK3576 I / Oとパワーエンベロープが十分であり、より小さなキャリアはピークのマルチメディアスループットよりも高価です。

## 参考資料 {#references}

- [Sige7 の製品資料](https://docs.armsom.org/armsom-sige7)
- [Sige シリーズのドキュメント](https://docs.armsom.org/sige-family-started)

## 公開前の確認 {#pre-publication-check}

- [ ] サンプル レート、期間サイズ、コーデック、イメージのバージョンを示します。
- [ ] xrun およびエンドツーエンドの測定を含みます。
- [ ] ボードの機能をアプリケーションの遅延から切り離してください。
