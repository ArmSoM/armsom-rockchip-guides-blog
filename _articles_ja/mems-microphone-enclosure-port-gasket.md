---
title: ケースを閉めると音がこもる？ MEMS マイクの音孔とパッキンを調べる
description: P2 Pro に外付けしたマイクがケース内でだけこもる場合、録音設定を固定し、組み立てのどの段階で音が変わるかを調べます。
excerpt: P2 Pro に外付けしたマイクがケース内でだけこもる場合、録音設定を固定し、組み立てのどの段階で音が変わるかを調べます。
translation_key: mems-microphone-enclosure-port-gasket
slug: mems-microphone-enclosure-port-gasket
lang: ja
date: '2026-12-14'
author: ArmSoM Editorial
category: media
products:
- P2 Pro
tags:
- MEMS
- P2 Pro
- PCB
image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image: /assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp
social_image_alt: 底面ポートまでの穴の位置と密閉面を確認します。
---

## 三つの録音をそろえる

音源とマイクを固定し、距離、角度、ゲインを保ちます。可能なら自動利得制御、ノイズ低減、ビームフォーミングを切ります。基板単体、通常の組み立て、パッキンの位置を直して同じトルクで締めた状態でスイープ音を録り、同じ帯域でレベルを比較します。

## 音の通り道を断面で見る

パネル、シリコーン、基板から底面ポートまでを描きます。細い入口の先に広い空洞があると共振することがあります。パッキンのずれは開口をふさぎ、シール内の開放ビアは筐体内の音を通します。組み直してピークが動けば隙間と圧縮量を調べます。

![底面ポートまでの穴の位置と密閉面を確認します。](/assets/fae-engineering-20261214/mems-microphone-enclosure-port-gasket-en.webp)

*底面ポートまでの穴の位置と密閉面を確認します。*

## 基板穴を試算する

底面ポート型では、資料の式でリングランド内径 S と音孔径 M から基板穴径 D を見積もります。S が 1.10 mm、M が 0.35 mm なら 0.80 mm です。製造前にメーカー推奨ランド、位置公差、バリを確認します。

```text
D = (S − M) × 0.6 + M
  = (1.10 − 0.35) × 0.6 + 0.35
  = 0.80 mm
```

同心なら半径方向の余裕は (0.80 − 0.35) ÷ 2 = 0.225 mm です。実装と穴加工のずれが重なる方向で差し引き、最も狭い側を確認します。パッキンのずれは別に考えます。

**押さえると直るなら厚くする？**

押圧で漏れと容積が同時に変わります。接触跡を確認し、同寸法の新品で組み直してから判断します。

## 技術資料と関連記事

- Rockchip 麦克风结构设计建议 V1.0 · p. 5–8 · 資料は改訂中です。量産前に部品仕様と最新版を確認してください。
- [ArmSoM P2 Pro](https://www.armsom.org/p2pro) · [P2 Pro ハードウェア資料](https://docs.armsom.org/armsom-p2pro)
- [ArmSoM マイクの配列テスト: スピーカー、録音一貫性と音声機能](/ja/articles/rockchip-microphone-array-test/)
