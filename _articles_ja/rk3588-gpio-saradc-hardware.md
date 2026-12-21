---
title: RK3588 GPIOとSARADC:ドメインとボタンの入力
description: RK3588 GPIOとSARADC:ドメインとボタン入力。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 GPIOとSARADC:ドメインとボタン入力。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-gpio-saradc-hardware
slug: rk3588-gpio-saradc-hardware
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
image: /assets/rk3588-hardware-series/rk3588-en-p92.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 GPIOとSARADC:ドメインとボタンの入力

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§2.1.10;2§2.3.2;§2.3.16

## 周辺機器を接続する前にドメインをチェック {#check-domains-before-connecting-peripherals}

PMUIO1、EMMCIO、VCCIO1およびVCCIO3は固定1.8Vです;PMUIO2、VCCIO2およびVCCIO4/5/6は1.8Vか3.3Vを選びます。 1.8Vのコンパニオンピンと選択可能なピンはS0/S3保持を混合してはならない固定。 一部のドメインの自動認識は、5V信号を許さない。

## ADCチャンネルがすべて無料でない {#not-all-adc-channels-are-free}

SARADCは12ビット、1MS/s、8つの入力が付いている0–1.8Vです;IN0_BOOTは熱心であり、IN1は10kΩの引き込みと回復を保ちます。 ボタンシリーズ抵抗器の前に使用済み入力とESDの近くで1nFを追加します。 ソースの ±35 キーコード/ 123mV 関係は 12 ビットの決断と不明確です; 想定された変換ではなく、実際のドライバーのスケーリングおよび測定電圧からしきい値を決定します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SARADC | 12ビット; 1MS /秒; 0–1.8V |
| 定款入力 | IN0_BOOT;IN1の回復 |
| 入力フィルタ | 1nFの |
| 回復プルアップ | 10kΩ |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 GPIOとSARADC:ドメインとボタン入力・2-71](/assets/rk3588-hardware-series/rk3588-en-p92.webp)](/assets/rk3588-hardware-series/rk3588-en-p92.webp)

オリジナル・PDF 92・2-71

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 イーサネット ハードウェア: GMAC、PHY およびクロックの方向](/ja/articles/rk3588-gmac-hardware-design/)
- [RK3588 UART, SPI, CAN, I2C, PWM割り当て](/ja/articles/rk3588-serial-control-hardware/)
