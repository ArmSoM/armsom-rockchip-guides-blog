---
title: RK3588 ESDおよびEMI:インターフェイス保護およびリターン道
description: RK3588 ESDおよびEMI:インターフェイス保護およびリターン道。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588 ESDおよびEMI:インターフェイス保護およびリターン道。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-esd-emi-hardware-design
slug: rk3588-esd-emi-hardware-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p208.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588 ESDおよびEMI:インターフェイス保護およびリターン道

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§5;§3.3.5

## 電流が入る場所の保護 {#place-protection-where-current-enters}

TVSはコネクターの近くで、または短距離の接地リターンが付いている排出の記入項目ポイントに属します。 リセット、クロック、ネットをエッジから外へ中断しないようにします。ガイドは少なくとも5mmで示唆しています。 より高い評価や容量を想定するよりも、信号積分分析でESDキャパシタンスとパッドを常に助けます。

## EMI診断をソースとカップリングパスで開始 {#start-emi-diagnosis-at-source-and-coupling-path}

壊れたリターン、長いスタブ、共通モード変換およびフィルターまたはシールドを選択する前に、供給を切り替えるチェック。 ヒートシンクは、結合エネルギーを放射することができます。接地オプションとテストを提供します。 一般シリーズ抵抗のアドバイスはUSB/HDMI/PCIeルールを上書きしません。 実際のエンクロージャ、ケーブル、接地および証明の状態をテストして下さい;設計指導は証明しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 敏感な網の端の間隔 | ≥5mm |
| クロックソースからシリーズレジスタまで | ≤400mil |
| パワープレーンエッジ参照 | 20H; H=力/地上の誘電体間隔 |
| 高速ESD | インターフェイス固有のキャパシタンス制限を使用する |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588 ESDおよびEMI:インターフェイス保護およびリターン道の3-42](/assets/rk3588-hardware-series/rk3588-en-p208.webp)](/assets/rk3588-hardware-series/rk3588-en-p208.webp)

オリジナル・PDF 208・3-42

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 熱設計:参照の抵抗およびシステム検証](/ja/articles/rk3588-thermal-hardware-design/)
- [RK3588アセンブリとストレージ:リフロー、MSL3およびベークレコード](/ja/articles/rk3588-assembly-storage-design/)
