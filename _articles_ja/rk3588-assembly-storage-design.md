---
title: RK3588アセンブリおよび貯蔵:退潮、MSL3および焼くレコード
description: RK3588アセンブリとストレージ:リフロー、MSL3およびベークレコード。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
excerpt: RK3588アセンブリとストレージ:リフロー、MSL3およびベークレコード。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。
translation_key: rk3588-assembly-storage-design
slug: rk3588-assembly-storage-design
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
image: /assets/rk3588-hardware-series/rk3588-en-p301.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588アセンブリおよび貯蔵:退潮、MSL3および焼くレコード

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§6–7

## プロセス値がパッケージに所属する {#process-values-belong-to-the-package}

ガイドリフロープロファイルは、RK3588チップに懸念しています。, 組み立てられたArmSoMモジュールを再フローする普遍的な許可はありません. ペーストの参照は2–10°Cおよび3–4時間の記録が付いている室温回復の貯蔵です。 合金、フラックス、板熱量および部品限界を製造業と確認して下さい。 LM7 LGAアセンブリはモジュールレベルのプロフィールを要求します。

## 累積水分曝露を追跡 {#track-cumulative-moisture-exposure}

RK3588は、MSL3で、168時間の床寿命を1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1回、30°C/60%RHです。 記録の湿気カード、開始時間および貯蔵;再シールは自動的に露出をリセットしません。 表7-2はパッケージの厚さ≤1.4mmの上の/below 72時間および焼く温度上の床生命を、区別します。 MSL1 行の 300°C は疑わしいと生産条件としてここに扱われません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| MSL3の床の生命 | ≤30°C/60%RHの168h |
| 焼く 125°C +10/-0°C (>72h/≤72h のオーバーラン) | 9h /7h |
| 焼く 90°C +8/-0°C (>72h/≤72h のオーバーラン) | 33h /23h |
| 焼く 40°C +5/-0°C (>72h/≤72h のオーバーラン) | 13日間 /9日間 |
| 焼くテーブルのパッケージの限界 | 厚さ ≤1.4mm |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588アセンブリとストレージ:リフロー、MSL3およびベークレコード·6-4](/assets/rk3588-hardware-series/rk3588-en-p301.webp)](/assets/rk3588-hardware-series/rk3588-en-p301.webp)

オリジナル・PDF 301・6-4

[![RK3588アセンブリとストレージ:リフロー、MSL3およびベークレコード·7-2](/assets/rk3588-hardware-series/rk3588-en-p303.webp)](/assets/rk3588-hardware-series/rk3588-en-p303.webp)

オリジナル・PDF 303・7-2

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 ESDとEMI:インターフェイス保護とリターンパス](/ja/articles/rk3588-esd-emi-hardware-design/)
