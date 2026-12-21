---
title: ヘッドホンは鳴るのに Linux が基板上のマイクで録音する場合
description: 再生と録音は別々に切り替わります。動作確認済みのヘッドセットを使い、端子の検出、入力一覧、録音ストリームの順に追います。
excerpt: 再生と録音は別々に切り替わります。動作確認済みのヘッドセットを使い、端子の検出、入力一覧、録音ストリームの順に追います。
translation_key: pulseaudio-headset-mic-source-routing
slug: pulseaudio-headset-mic-source-routing
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Sige7
tags:
- PulseAudio
- ALSA
- ES8388
image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image: /assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp
social_image_alt: 端子の変化から入力一覧を経て、アプリが使う録音経路を確認します。
---

## 抜き差し前後で比較する

ジャックのマイク接点とプラグの配線を確認します。カード一覧からアナログコーデックを探し、下の 0 を該当番号に置き換えて抜き差し前後の値を読みます。ES8388 の例では Headphone Jack と Headset Mic Jack が別に表示されます。名称はドライバーによって変わります。

## 録音中のアプリを特定する

録音を続けながら `pactl info` でサーバーを確認します。短縮表示の `source-outputs` の第 2 列を sources の番号と照合します。`.monitor` で終わる入力では、再生音を取り込んでいる可能性があります。

```bash
cat /proc/asound/cards
amixer -c 0 contents | grep -i -A 3 jack
pactl info
pactl list short sources
pactl list short source-outputs
pactl list sources
```

![端子の変化から入力一覧を経て、アプリが使う録音経路を確認します。](/assets/fae-engineering-20261215/pulseaudio-headset-mic-source-routing-en.webp)

*端子の変化から入力一覧を経て、アプリが使う録音経路を確認します。*

## 変化が途切れる場所を探す

ヘッドホンだけ反応するなら配線とドライバーの検出機能を確認します。両方反応して入力ポートが出ない場合はプロファイルと UCM の経路を調べます。PipeWire ならセッション管理の設定も確認します。

Sige7 などで同じカードの二つのマイクが一つの入力を共用する場合、番号が同じでも pactl list sources の Active Port が変わることがあります。

**既定の入力を変えても反映されません**

既存の録音が古い入力を使い続ける場合があります。録音を開き直して番号と使用中のポートを確認し、二つのマイクに順番に話して再生します。

## 技術資料と関連記事

- Rockchip · PulseAudio V1.0.0 · RK-KF-YF-930 · p. 3–4, 7, 11–12
- [ArmSoM Sige7](https://www.armsom.org/sige7) · [Sige7 ハードウェア資料](https://docs.armsom.org/armsom-sige7)
- [RockchipPulseAudio: UCM/UCM2およびJACKの検出](/ja/articles/181-rockchip-pulseaudio/)
- [PulseAudio · pactl](https://manpages.debian.org/trixie/pulseaudio-utils/pactl.1.en.html)
