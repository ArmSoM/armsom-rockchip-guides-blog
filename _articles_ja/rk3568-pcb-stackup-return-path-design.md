---
title: RK3568 PCBの設計:積み重ね、脱出のルーティングおよびリターン・パス
description: RK3568 PCBの設計:積み重ね、脱出のルーティングおよびリターン・パス — ソースベースの回路、インターフェイス制約、PCBおよび検証境界。
translation_key: rk3568-pcb-stackup-return-path-design
slug: rk3568-pcb-stackup-return-path-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- PCB
image: /assets/localized/figures/en/2a4b543f2cd1aa1d3d5f.webp
excerpt: RK3568 PCBの設計:積み重ね、脱出のルーティングおよびリターン・パス — ソースベースの回路、インターフェイス制約、PCBおよび検証境界。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568 PCBの設計:積み重ね、脱出のルーティングおよびリターン・パス

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §3.1–3.2 · EN PCB V1.0.0 §1.1–1.26**

## リファレンススタッキングは製造注文ではありません {#a-reference-stackup-is-not-a-fabrication-order}

中国語ガイドでは4層、6層のレイヤーを説明します。 6層の事例は、TOP-GND-POWER–Signal–GND-Bottom; 1.6mmの厚さと1oz銅は参照条件です。 誘電体、銅およびラミネーションはインピーダンスに影響を及ぼします、従ってターゲット インピーダンスおよび許容に対して製作者との幅/spacingを再計算して下さい。 4層の一例として、周辺機器構成が4層の信号や熱要件を満たしているわけではありません。

## エスケープ中にパワーとグラウンドチャネルを残します {#leave-power-and-ground-channels-during-escape}

外側の2つのボール列は参照4milエスケープを使用します。 定期的に内列を整理する。 ソースは、飛行機チャネルを保存するために、2〜4列ごとに行を介して空席を提案します。 高速信号が参照平面を変えるとき、近くのステッチの地面を置く;差分参照の間隔は<30milです。 平面エッジから40milの高速トレースを保ち、その近くでミスマッチを補正します。

## 別の制約源として英語ガイドを使う {#use-the-english-guide-as-a-separate-constraint-source}

45ページ英語文書は、USB、SATA、PCIe、ディスプレイ、ストレージ、RGMII、DDRルーティングルールを追加します。 199ページの中国語ガイドの翻訳ではありません。 ユニット、厳格な対包括限界、およびミニマに対する推奨事項を保存します。 DDRコマンド、データ、制御、およびECCテーブルはトポロジーに依存します。 1つの全バス長ルールはそれらを置き換えることができません。 サインオフには制約、例外、シミュレーションレコードが含まれる必要があります。

## パワーレイアウトやコネクタのレビュー {#review-power-layout-as-well-as-connectors}

リターンパス、PMICの転換のループ、SoCのフィードバックおよび高現在の銅を分解することはすべて安定性に影響を与えます。 DDR/HDMI/USB/display 干渉から Wi-Fi モジュールを離れた状態に保ちます。 アンテナ送りは、参照50Ω、短絡、ブランチフリーです。 VBAT参照幅は>40milです。 実際のスタッキング、製造、ケーブル、エンクロージャーを使用して、SI/PI およびラジオの検証を完了します。 ソースコードのライン幅は、あらゆるラミネートの汎用インピーダンス値ではありません。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| 6層例 | TOP–GND–POWER–シグナル–GND–ボトム |
| アウターボールエスケープ | 4mil リファレンス |
| 信号→GND経由 | <30mil 参照 |
| 信号 → 平面の端 | ≥40mil 参照 |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568 PCBの設計:積み重ね、脱出のルーティングおよびリターン・パス—中国のハードウェア ガイド、PDF 137](/assets/localized/figures/en/2a4b543f2cd1aa1d3d5f.webp)](/assets/localized/figures/en/2a4b543f2cd1aa1d3d5f.webp)

中国語のハードウェアガイド・PDF 137

[![RK3568 PCBの設計:積み重ね、脱出のルーティングおよびリターン・パス—中国のハードウェア ガイド、PDF 138](/assets/localized/figures/en/cb2be08f0bda97dd66b6.webp)](/assets/localized/figures/en/cb2be08f0bda97dd66b6.webp)

中国語のハードウェアガイド・PDF 138

[![RK3568 PCBの設計: 積み重ね、脱出のルーティングおよびリターン・パス — 中国ハードウェア ガイド、PDF 141](/assets/localized/figures/en/4774ab7c28f6392e77f3.webp)](/assets/localized/figures/en/4774ab7c28f6392e77f3.webp)

中国語のハードウェアガイド・PDF 141

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 音声と制御:I2S、UART、SPI、CAN、I2C](/ja/articles/rk3568-audio-control-interfaces-hardware/)
- [RK3568 の量産前レビュー：熱設計、ESD、実装、保管](/ja/articles/rk3568-thermal-esd-assembly-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
