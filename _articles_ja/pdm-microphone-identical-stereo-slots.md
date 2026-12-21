---
title: PDM の左右が同じ音になるとき、2 個目のマイクをどう確認するか
description: P2 Pro の外付け音声回路でステレオ WAV を取得できても、両方のマイクが動作したとは限りません。音源の位置を変え、共有データ線を確認します。
excerpt: P2 Pro の外付け音声回路でステレオ WAV を取得できても、両方のマイクが動作したとは限りません。音源の位置を変え、共有データ線を確認します。
translation_key: pdm-microphone-identical-stereo-slots
slug: pdm-microphone-identical-stereo-slots
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- PDM
- P2 Pro
- SDI
image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image: /assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp
social_image_alt: マイクが交互に DATA を駆動します。Z は高インピーダンスです。
---

## ソフト側の複製を除く

ミキサー、モノラル複製、音声処理を通さず 2 チャンネルを収録します。小型スピーカーを A、次に B に近づけ、音のある区間で大きい側が入れ替わるか調べます。左右のサンプル値も比較します。無音区間の一致だけでは判断できません。

`stereo.wav` の先頭 5 秒を 16 ビットステレオ PCM で読み、両方がゼロの組を除いて一致数を数えます。分母がゼロなら録り直します。

```python
import wave
from struct import iter_unpack

with wave.open("stereo.wav", "rb") as w:
    if (w.getnchannels(), w.getsampwidth()) != (2, 2):
        raise ValueError("16-bit PCM stereo WAV required")
    data = w.readframes(w.getframerate() * 5)
pairs = list(iter_unpack("<hh", data))
active = [(a, b) for a, b in pairs if a or b]
print("L == R", sum(a == b for a, b in active), "/", len(active))
```

## 空きスロットで信号を拾う理由

DATA を共有するマイクは L/R を逆に設定し、交互に駆動します。片方が未実装またははんだ不良だと、高インピーダンスになった線に直前のレベルが残り、受信側が同じビットを読むことがあります。

![マイクが交互に DATA を駆動します。Z は高インピーダンスです。](/assets/fae-engineering-20261214/pdm-microphone-identical-stereo-slots-en.webp)

*マイクが交互に DATA を駆動します。Z は高インピーダンスです。*

## スロットから実装に戻る

仕様書でクロックのエッジと有効区間を調べ、良品と CLK、DATA、選択端子、接合部を比較します。資料では工場検査用の放電負荷に 2.2 kΩ を挙げています。駆動能力とタイミングの余裕を確認してから試作機で評価します。

両方の位置で 120000 / 120000 ならアプリの手前で収録します。生の左右が違えばアプリの経路を確認し、そこでも一致すれば 2 個目の DATA 駆動を調べます。少数の一致からはんだ不良は判定できません。

**左右が逆なら？**

各マイクの位置と収録番号を照合します。資料の `LR_CH_EX` は全 SDI 経路に作用するため、一組だけ逆のときは注意が必要です。

## 技術資料と関連記事

- Rockchip PDM 接口硬件应用指南 V1.1 · p. 5–6 · 資料は改訂中です。量産前に部品仕様と最新版を確認してください。
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro ハードウェア資料](https://docs.armsom.org/armsom-p2pro)
- [RK3308マイクロフォン配列:アナログ、I2S、PDMおよびループバック](/ja/articles/rk3308-audio-array-hardware-design/)
