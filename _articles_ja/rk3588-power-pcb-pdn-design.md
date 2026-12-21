---
title: RK3588力PCBおよびPDN:銅、リターンおよびdecoupling
description: RK3588力PCBおよびPDN:銅、リターンおよびdecoupling。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588力PCBおよびPDN:銅、リターンおよびdecoupling。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-power-pcb-pdn-design
slug: rk3588-power-pcb-pdn-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p222.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588力PCBおよびPDN:銅、リターンおよびdecoupling

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3 (2023-02-13)、EN**・§3.4.2

## コンデンサのカウントが十分ではありません {#capacitor-count-is-not-enough}

電流式バック入出力コンデンサのカウントで地面を合わせ、プラスサイドバイスと一致する必要があります。 パーフォレーションを経由した後、効果的な銅幅とボトルネックを調べる。重要な電力接続の熱依存性ネックを避けます。 RK806配置は、距離を最小限に抑えるのではなく、熱分布で短い電力パスのバランスをとります。

## 周波数帯域によるインピーダンスをチェック {#check-impedance-by-frequency-band}

表3-7は1つの普遍的なコンデンサーの価値ではなく、周波数依存のBIG PDNターゲットを、置きます。 モデルは調整装置、平面、ビアス、パッケージおよびコンデンサーESR/ESLを必要とします。 これらは、ArmSoMの結果を測定しない参照勧告です。 負荷ステップの間にドロップおよびリングを測定し、温度、時計および間違いと相関します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ビッグPDN 100kHz-1MHz | ≤0.02Ω |
| ビッグPDN 1-30MHz | ≤0.03Ω |
| ビッグPDN 30-100MHz | ≤0.1Ω |
| 参照の流れ(<1V) | 0.5A; ソース 0.5×0.3mm 一例を経由 |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 力 PCB および PDN: 銅、リターンおよびdecoupling · 3-60](/assets/rk3588-hardware-series/rk3588-en-p222.webp)](/assets/rk3588-hardware-series/rk3588-en-p222.webp)

オリジナル・PDF 222・3-60

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 高速基板: 8GT/s を超えるパッドとビア](/ja/articles/rk3588-high-speed-pcb-review/)
- [RK3588 熱設計:参照の抵抗およびシステム検証](/ja/articles/rk3588-thermal-hardware-design/)
