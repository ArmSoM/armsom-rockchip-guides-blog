---
title: 'RK3588 の可聴周波ハードウェア: I2S、PDM およびマイクロフォンの配列'
description: 'RK3588 オーディオハードウェア: I2S、PDM、マイクアレイ。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588 オーディオハードウェア: I2S、PDM、マイクアレイ。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-audio-hardware-design
slug: rk3588-audio-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p158.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 の可聴周波ハードウェア: I2S、PDM およびマイクロフォンの配列

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.9;3.4§.20

## 内部および外部インターフェイスを分けて下さい {#separate-internal-and-external-interfaces}

唯一の 4 つの 11 の I2S インターフェイスは外部に露出します。, 他の人はビデオを提供します。. I2S0/1は8つのチャネルおよびI2S/PCM/TDMを支えます、一方I2S2/3は2チャネルI2S/PCMを提供します。 内部カウントはキャリアポートカウントではありません。 コードc/ADC/DAC を選択した後、マスター/スレーブ、MCLK、SCLK/LRCK、単語幅、サンプルレートを定義します。

## 時計とアナログパスを一緒にレビューする {#review-clocks-and-analog-paths-together}

複数のI2S/PDM装置にダイシーチェーンクロックを使用し、長い枝を避ける。 ガイドは、SoCで22Ω以上を推奨し、別途ガードクロックルートをお勧めします。 マイクとアンプはDDR、ディスプレイ、RF、インダクタから離れたパスを保ちます。 再生参照で配列は、チャンネル同期とソフトウェアマッピングチェックを必要とし、単に聞こえない録画ではなく、.

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 外部 I2S | 4グループ |
| I2S0/1; I2S2/3 | 8チャンネル; 2チャンネル |
| 源の幅/サンプル率 | 16～32bit/192kHzまで |
| 時計シリーズ参照 | 22Ω |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 オーディオハードウェア: I2S、PDM、マイクアレイ・ 2-165](/assets/rk3588-hardware-series/rk3588-en-p158.webp)](/assets/rk3588-hardware-series/rk3588-en-p158.webp)

オリジナル・PDF 158・2-165

[![RK3588 オーディオハードウェア: I2S、PDM、マイクアレイ・ 2-171](/assets/rk3588-hardware-series/rk3588-en-p167.webp)](/assets/rk3588-hardware-series/rk3588-en-p167.webp)

オリジナル・PDF 167・2-171

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 DPとeDP:共有PHY、AUXとカップリング](/ja/articles/rk3588-dp-edp-hardware-design/)
- [RK3588 イーサネット ハードウェア: GMAC、PHY およびクロックの方向](/ja/articles/rk3588-gmac-hardware-design/)
