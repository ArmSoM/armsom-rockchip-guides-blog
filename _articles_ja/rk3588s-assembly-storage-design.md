---
title: RK3588Sアセンブリおよび貯蔵:退潮、MSL3および焼くレコード
description: RK3588Sアセンブリとストレージ:リフロー、MSL3およびベークレコード。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
excerpt: RK3588Sアセンブリとストレージ:リフロー、MSL3およびベークレコード。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
translation_key: rk3588s-assembly-storage-design
slug: rk3588s-assembly-storage-design
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM7s
- Sige7s
tags:
- RK3588S
- ハードウェア設計
- CM7s
- スカイプ7s
image: /assets/localized/figures/en/08ed03b27a5705dedf67.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sアセンブリおよび貯蔵:退潮、MSL3および焼くレコード

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§6–7

## プロセス限界は破片のパッケージに適用します {#process-limits-apply-to-the-chip-package}

退潮プロファイルは、RK3588Sチップをカバーします。, 完全なCM7SモジュールまたはSige7Sボードを再フローする権限はありません. 参照はんだペーストの貯蔵室温で3–4時間温暖な2-10°Cです。 生産工学は合金、変化、板熱固まりおよびコネクターの限界を再構成しなければなりません。 モジュール接続の製品の組立指示に従ってください。

## 累積水分曝露を追跡 {#track-cumulative-moisture-exposure}

RK3588Sは、MSL3で、168時間の床寿命を1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1時間で1回、30°C/60%RHです。 記録の湿気カード、開始時間および貯蔵;再シールは自動的に露出をリセットしません。 表7-2はパッケージの厚さ≤1.4mmの上の/below 72時間および焼く温度上の床生命を、区別します。 MSL1 行の 300°C は疑わしいと生産条件としてここに扱われません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| MSL3の床の生命 | ≤30°C/60%RHの168h |
| 焼く 125°C +10/-0°C (>72h/≤72h のオーバーラン) | 9h /7h |
| 焼く 90°C +8/-0°C (>72h/≤72h のオーバーラン) | 33h /23h |
| 焼く 40°C +5/-0°C (>72h/≤72h のオーバーラン) | 13日間 /9日間 |
| 焼くテーブルのパッケージの限界 | 厚さ ≤1.4mm |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588Sアセンブリとストレージ:リフロー、MSL3およびベークレコード·6-4](/assets/localized/figures/en/08ed03b27a5705dedf67.webp)](/assets/localized/figures/en/08ed03b27a5705dedf67.webp)

中国語オリジナル・PDF 238・6-4

[![RK3588Sアセンブリとストレージ:リフロー、MSL3およびベークレコード·7-2](/assets/localized/figures/en/4049e952506b2916141d.webp)](/assets/localized/figures/en/4049e952506b2916141d.webp)

中国語オリジナル・PDF 240・7-2

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S ESDとEMI:インターフェイス保護とリターンパス](/ja/articles/rk3588s-esd-emi-hardware-design/)
