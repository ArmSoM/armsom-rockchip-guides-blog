---
title: RK3506 の DSMAudio が大音量でひずむときの RC 分圧設計
description: 分圧抵抗を変更すると、アンプの入力振幅と遮断周波数が同時に変わります。RK3506G の回路例で両方を計算します。
excerpt: 分圧抵抗を変更すると、アンプの入力振幅と遮断周波数が同時に変わります。RK3506G の回路例で両方を計算します。
translation_key: rk3506-dsmaudio-rc-divider-clipping
slug: rk3506-dsmaudio-rc-divider-clipping
lang: ja
date: '2026-12-15'
author: ArmSoM Editorial
category: media
products:
- Forge1
tags:
- RK3506G
- DSMAudio
- RC
image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image: /assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp
social_image_alt: 片側のモデルで R2 は分圧比と時定数の両方に影響します。
---

## どこでクリップするか

DSM の差動出力と復元フィルターを確認します。小さな正弦波から徐々にレベルを上げ、フィルター後の差動波形とアンプ出力を比べます。Vrms と Vpp を混ぜずに同じ単位で記録します。Forge1 は RK3506J 搭載のため、回路を別途確認します。

## 分圧抵抗を計算に含める

片側を直列の R1 と、基準点に並列接続した R2、C で表します。アンプの入力インピーダンスが十分高く、順に 5.6 kΩ、1 kΩ、5.6 nF なら、低域のゲインは約 0.152、コンデンサーから見た抵抗は約 848 Ω です。

```text
A = R2 / (R1 + R2) = 1 / 6.6
R_eq = (R1 × R2) / (R1 + R2) ≈ 848 Ω
f_c = 1 / (2π × R_eq × C) ≈ 33.5 kHz
```

![片側のモデルで R2 は分圧比と時定数の両方に影響します。](/assets/fae-engineering-20261215/rk3506-dsmaudio-rc-divider-clipping-en.webp)

*片側のモデルで R2 は分圧比と時定数の両方に影響します。*

## 実際の負荷で再測定する

片側の等価入力を 3.3 Vpp とすると低域で約 0.50 Vpp、遮断周波数は約 33.5 kHz です。実際の入力負荷も並列に含め、差動ペアの両側を対称にします。許容差動振幅と同相範囲を確認し、周波数特性を測り直します。

たとえば容量だけを 11.2 nF に倍増すると理想的な遮断周波数は約 16.75 kHz まで下がります。低域の過負荷はほとんど改善しません。

**容量を増やすだけで直りますか？**

遮断周波数は下がりますが、低域の分圧比はほぼ変わりません。まずアンプ入力に余裕があるか確認します。

## 技術資料と関連記事

- Rockchip · DSMAudio Interface Circuit Design V1.2 · 2026-03-03 · p. 7–9
- [ArmSoM Forge1](https://www.armsom.org/product-page/forge1) · [Forge1 ハードウェア資料](https://docs.armsom.org/armsom-forge1)
- [RK3506の可聴周波設計:SAI、PDM、ASRCおよびDSM](/ja/articles/rk3506-audio-hardware-design/)
