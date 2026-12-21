---
title: 'RK3588 HDMI RX: キャプチャ入力、CEC、DDC レベル'
description: 'RK3588 HDMI RX: キャプチャ入力、CEC、DDC レベル。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588 HDMI RX: キャプチャ入力、CEC、DDC レベル。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-hdmi-rx-hardware-design
slug: rk3588-hdmi-rx-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p133.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 HDMI RX: キャプチャ入力、CEC、DDC レベル

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.3.7.4;§3.4.7

## RXはTXワイヤーで縛られた後方にではないです {#rx-is-not-tx-wired-backwards}

表2-24は、RXデータ/クロックおよび200Ωで2.2Ω、REXTから地面へ1%を使用します。 HPDは、参照MOS回路を介してソースに向かって受信機から駆動されます。 TXカップリングとバイアスネットワークを受信機にコピーしないでください。 方向、参照抵抗器および供給を最初に確認して下さい。

## 電源オフ時に漏れをチェック {#check-leakage-while-powered-off}

HDMI DDC は 5V を使用しますが、RK3588 IO は 5V を許容しません; レベル変換を保持します。 TX 27kΩ値ではなく56kΩRX参照抵抗器でCECは分離を必要とします。 動力を与えられた源/無電力受信機の漏出、HPD、EDIDの読書、ターゲット捕獲のフォーマットおよびケーブルの安定性をテストして下さい。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| RXシリーズ / REXT | 2.2Ω / 200Ω ±1% |
| RX CECリファレンス | 56kΩ |
| 差動/長さ | 100Ω ±10%/<6in |
| クロックデータ不一致 | <480mil> |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 HDMI RX: キャプチャ入力、CEC、DDCレベル・2-131](/assets/rk3588-hardware-series/rk3588-en-p133.webp)](/assets/rk3588-hardware-series/rk3588-en-p133.webp)

オリジナル・PDF 133・2-131

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588カメラ:CSI、D/C PHY、CIF計画](/ja/articles/rk3588-camera-hardware-design/)
- [RK3588 HDMI TX:FRL,TMDS,互換性回路](/ja/articles/rk3588-hdmi-tx-hardware-design/)
