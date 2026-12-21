---
title: RK3588熱設計:参照の抵抗およびシステム検証
description: RK3588熱設計:参照の抵抗およびシステム検証。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588熱設計:参照の抵抗およびシステム検証。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-thermal-hardware-design
slug: rk3588-thermal-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p293.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588熱設計:参照の抵抗およびシステム検証

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§4

## シミュレーションはモジュールの温度上昇ではないです {#simulation-is-not-module-temperature-rise}

表4-1は指定のパッケージおよびJEDECのfinite要素PCBモデルから来ます:101×114mm、1.6mm、10の層、脱熱器無し。 AIM7、LM7 キャリア、Sige7エンクロージャに直接適用しないでください。θJA、θJB、θJC は異なる参照ポイントを使用し、交換可能なヒートシンク入力ではありません。

## 有効な熱道および保護 {#validate-thermal-paths-and-protection}

ダイ・ツー・インターフェイス、ヒートシンク、エンクロージャ、周囲のパス、取り付け圧力、電気絶縁を確認してください。 20-50mm RK3588/RK806の間隔は、モジュールの内部を変更する指示ではなく、ボード参照です。 実際のBSP熱方針で持続的なワークロード、頻度、温度および適用潜在能力をテストして下さい;保護を不満することは性能を発揮しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ソースθJA / θJB / θJC | 8.7 / 3.5 / 0.12 °C / W;シミュレーション |
| ソースPCB | 101×114mm;1.6mm;10層 |
| PMIC-SoC リファレンス・スペーシング | RK3588–RK806: 20–50mm |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588熱設計:参照の抵抗およびシステム検証・4-1](/assets/rk3588-hardware-series/rk3588-en-p293.webp)](/assets/rk3588-hardware-series/rk3588-en-p293.webp)

オリジナル・PDF 293・4-1

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 電源基板と PDN: 銅、リターン、デカップリング](/ja/articles/rk3588-power-pcb-pdn-design/)
- [RK3588 ESDとEMI:インターフェイス保護とリターンパス](/ja/articles/rk3588-esd-emi-hardware-design/)
