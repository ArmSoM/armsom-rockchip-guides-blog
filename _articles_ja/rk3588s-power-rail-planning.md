---
title: 'RK3588Sの柵: 起動の条件および未使用PHYs'
description: 'RK3588S レール: 起動要件と未使用 PHYs. RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
excerpt: 'RK3588S レール: 起動要件と未使用 PHYs. RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
translation_key: rk3588s-power-rail-planning
slug: rk3588s-power-rail-planning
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
image: /assets/localized/figures/en/5b98d5a0abc864d81397.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sの柵: 起動の条件および未使用PHYs

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.2.1–2.2.2

## 未使用機能は、非非破壊レールを禁止します {#unused-functions-do-not-imply-removable-rails}

表2-9はCPU、GPU、NPU、VDENC、DDR、PMU、SARADC、OTP、EMMCIO、VCCIO2、USB2 PHYおよびTYPEC0のための初期供給を要求します。 起動を記録し、実行し、睡眠、負荷、さざ波およびレールごとのdecoupling。 ソフトウェア電源ダウンは、初期供給要件を放棄しません。

## それぞれのコンボのフィ {#check-each-combo-phy}

RK3588SはPCIe2.0/SATA3.0 PHY0およびPCIe2.0/SATA3.0/USB3.0 PHY2、それぞれ0.85Vおよび1.8V柵を提供します。 ソースは、SATA/USB の機能が除外された後だけ、未使用の PHY を保ちません。 TYPEC0は別の必須の起動の供給の条件を持っています。 MIPI は、名前とピーク電流のテキストを一貫性のあるものにします。回路図を交差チェックします。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| PCIe2.0アナログのさざ波 | 0.85V: <20mV; 1.8V: <50mV |
| PHY用品 | PHY0 / PHY2: 0.85V + 1.8V |
| 必須スタートアップ | TYPEC0_DP0;USB2 PHY;テーブル2-9 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S レール: 起動要件と未使用 PHYs · 2-46](/assets/localized/figures/en/5b98d5a0abc864d81397.webp)](/assets/localized/figures/en/5b98d5a0abc864d81397.webp)

中国語オリジナル・PDF 60・2-46

[![RK3588S レール: 起動要件と未使用 PHYs · 2-47](/assets/localized/figures/en/14b57e59025cf409746c.webp)](/assets/localized/figures/en/14b57e59025cf409746c.webp)

中国語オリジナル・PDF 61・2-47

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S 起動と回復: マスクローム, JTAG と UART](/ja/articles/rk3588s-boot-debug-hardware/)
- [RK3588S 電源シーケンシング:RESETn,S0/S3](/ja/articles/rk3588s-power-sequencing-design/)
