---
title: RK3576 のリフロー検査でピークが同じ 245 ℃ でも差が出る理由
description: RK3576 を SAC305 で実装するときは基板上の温度履歴を確認します。最高温度が同じでも、220 ℃ を超える時間には差が出ます。
excerpt: RK3576 を SAC305 で実装するときは基板上の温度履歴を確認します。最高温度が同じでも、220 ℃ を超える時間には差が出ます。
translation_key: rk3576-sac305-reflow-time-above-220
slug: rk3576-sac305-reflow-time-above-220
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- SAC305
- SMT
image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image: /assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp
social_image_alt: 予熱保持、220 ℃ 超の区間、ピークを区別した模式図です。
---

## 測定点を基板に対応させる

試作基板で広い銅箔の近くと温度が上がりやすい場所を選び、熱電対の位置、板厚、投入量、搬送速度を記録します。参考値は昇温 1～2 ℃/秒、150～180 ℃ で 60～90 秒です。炉の設定値だけでは確認できません。

## 二つの通過時刻を引く

例では A が 176 秒で 220 ℃ を超え、243 秒で戻ります。差は 67 秒で目安の 60～80 秒に入ります。B は 54 秒です。どちらも 245 ℃ に達していても B は再確認します。

```text
A    243 s − 176 s = 67 s    ✓  60–80 s
B    246 s − 192 s = 54 s    <  60 s
```

![予熱保持、220 ℃ 超の区間、ピークを区別した模式図です。](/assets/fae-engineering-20261214/rk3576-sac305-reflow-time-above-220-en.webp)

*予熱保持、220 ℃ 超の区間、ピークを区別した模式図です。*

## ピーク時間は別に扱う

資料には 245 ± 5 ℃、ピーク時間 15～30 秒、推奨冷却速度は絶対値で 2 ℃/秒以下とあります。ピーク区間を実装先と取り決め、ペーストと他部品の制限を確認して全点を再測定します。

同じ構成の別の試験基板を 180° 回し、搬送速度と測定位置をそろえます。低温部が銅箔とともに動けば局所熱容量を、炉の同じ側に残ればレール、風量、投入状態を確認します。

**CM5 キャリアのコネクタにも使える？**

対象は RK3576 単体です。基板図とコネクタ仕様を確認します。CM001 の場合は下記 2 文書を必ず確認し、底面 100 ピン BTB ソケットは酸化を抑えるため窒素リフローを優先します。

- CM001 贴片工艺说明.docx
- CM001-1V2_PCBA加工工艺说明-V1.0.docx

## 技術資料と関連記事

- RK3576 Reflow 工艺参考 · p. 1
- [ArmSoM CM5](https://www.armsom.org/cm5) · [CM5 ハードウェア資料](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5) · [Sige5 ハードウェア資料](https://docs.armsom.org/armsom-sige5)
- [RK3576 のハードウェア立ち上げ：最小システムと初回電源投入の確認](/ja/articles/rk3576-hardware-bringup/)
