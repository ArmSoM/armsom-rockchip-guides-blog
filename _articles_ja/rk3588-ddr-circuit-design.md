---
title: RK3588 DDR回路:LPDDR4/4X/5および容量
description: RK3588 DDR回路:LPDDR4/4X/5および容量。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 DDR回路:LPDDR4/4X/5および容量。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-ddr-circuit-design
slug: rk3588-ddr-circuit-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p40.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 DDR回路:LPDDR4/4X/5および容量

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§2.1.7

## 容量とテンプレートを一緒に選択 {#select-capacity-and-template-together}

V1.3は、チャネルごとの8GBおよび32GBの合計を形作る4つの16ビット チャネルを、記述します。 回路図 32ビット CH0/CH1は、4GB+2GBなどの非等容量を使用することはできません。 これは、他のバリアントやBSP後の記述ではなく、ガイドバージョンのスコープです。 メモリー部分、パッケージ、ファームウェア、テンプレートをセットとして確認します。

## 電圧とマッピングはラベル変更ではなく {#voltage-and-mapping-are-not-label-changes}

32ビットのデバイスは、ポイントツーポイントDQ/CAを使用します。 互換性のあるテンプレートは、R3811とOMits R3808 LPDDR4に適合し、LPDDR4Xのためにこれを逆転させます。 これらの指定者は、ソーステンプレートに属し、別の回路図のネットを確認します。 LPDDR5は、独自のWCK、マッピング、供給を必要としています。 AIM7/LM7はDDRを統合し、キャリアを移すことは力、インターフェイスおよび冷却を入れます。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| V1.3 バス | 4×16bit =64bit |
| V1.3 アドレス | 8GB/チャンネル; 32GB合計 |
| CH0 / CH1 | 等量容量 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 DDR回路:LPDDR4/4X/5および容量・2-12](/assets/rk3588-hardware-series/rk3588-en-p40.webp)](/assets/rk3588-hardware-series/rk3588-en-p40.webp)

オリジナル・PDF 40・2-12

[![RK3588 DDR回路:LPDDR4/4X/5および容量・2-18](/assets/rk3588-hardware-series/rk3588-en-p43.webp)](/assets/rk3588-hardware-series/rk3588-en-p43.webp)

オリジナル・PDF 43・2-18

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 と RK806: シングルとデュアル PMIC のパワーツリー](/ja/articles/rk3588-rk806-pmic-design/)
- [RK3588 DDRルーティング:長さと遅延マッチング](/ja/articles/rk3588-ddr-pcb-routing/)
