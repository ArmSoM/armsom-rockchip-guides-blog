---
title: RK3588 DPおよびeDP:共有PHYs、AUXおよびカップリング
description: RK3588 DPとeDP:共有PHY、AUXおよびカップリング。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 DPとeDP:共有PHY、AUXおよびカップリング。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-dp-edp-hardware-design
slug: rk3588-dp-edp-hardware-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- ハードウェア設計
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p146.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 DPおよびeDP:共有PHYs、AUXおよびカップリング

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.8.1;§2.3.8.3;§3.4.4;§3.4.13

## 類似名は同一回路を意味しません {#similar-names-do-not-mean-identical-circuits}

DP0/1はUSB Type-CとPHYを共有します。 eDPはHDMI TXと共有します。 DPの主なリンクは、100nF、eDPの主なリンク220nF、およびAUX 100nFを使用します。 インピーダンス、カップリング、ピン交換はしないでください。 ケーブル、コネクター、表示入出力、BSPはチャネルのあらゆる部分です。

## 未使用時でもTYPEC0は接続が必須です {#typec0-has-mandatory-connections-even-when-unused}

TYPEC0_DP0 の供給と8.2kΩ、1% REXT を TYPEC0 が未使用であっても指示するようにしてください。 インターフェイスの近くでeDP AUXをカップルし、参照の偏差の規定を保持します。 ソース見出しは、体がV1.3と述べている間、eDP1.4を言います。追加のプロトコル機能を必要としない明示的な電気的要件を使用します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| DP専用/USB-DPインピーダンス | 100Ω / 95Ω; ±10% |
| eDPインピーダンス | 90Ω±10%; 一致ケーブル |
| 主要なリンクのカップリングDP/eDP | 100nF / 220nF / カートン |
| AUXカップリング | スタンダード |
| 全長/イントラペア | <6in / <6mil> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 DPとeDP:共有PHY、AUX、カップリング・2-151](/assets/rk3588-hardware-series/rk3588-en-p146.webp)](/assets/rk3588-hardware-series/rk3588-en-p146.webp)

オリジナル・PDF 146・2-151

[![RK3588 DPとeDP:共有PHY、AUX、カップリング・2-160](/assets/rk3588-hardware-series/rk3588-en-p152.webp)](/assets/rk3588-hardware-series/rk3588-en-p152.webp)

オリジナル・PDF 152・2160

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 MIPI ディスプレイ: D-PHY, C-PHY, パネルの統合](/ja/articles/rk3588-mipi-display-hardware/)
- [RK3588 オーディオハードウェア:I2S、PDM、マイク配列](/ja/articles/rk3588-audio-hardware-design/)
