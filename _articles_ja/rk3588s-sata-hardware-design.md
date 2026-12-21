---
title: 'RK3588S SATA: 3つのコントローラーおよび共有PHYs'
description: 'RK3588S SATA: 3つのコントローラーおよび共有PHYs。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
excerpt: 'RK3588S SATA: 3つのコントローラーおよび共有PHYs。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
translation_key: rk3588s-sata-hardware-design
slug: rk3588s-sata-hardware-design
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
image: /assets/localized/figures/en/2809a71298102cb343df.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S SATA: 3つのコントローラーおよび共有PHYs

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.5;§3.4.7

## 最初に mux の行列を引く {#draw-the-mux-matrix-first}

2つのRK3588S SATAコントローラーはPCIe2.0と共有されるPIPE_PHY0およびPIPE_PHY2を使用します;PHY2はまたUSB3 HOST2を提供します。 ガイドは、CM7S または Sige7S が両方のポートを露出する保証ではなく、1.5/3/6Gbps およびポートのマルチプライヤーをリストします。 コネクタとBSPの設定を選択する前に、製品文書から利用可能なチャネルを決定します。

## 信号を検証し、電源を別々に駆動 {#validate-signals-and-drive-power-separately}

リファレンスは、TXとRXの両方で10nFを使用し、できれば0201;PCIeコンデンサをコピーしないでください。 SATA_CP_DET、MP_SWITCHおよびCP_PODは共有された制御資源です、従って熱プラグはdeliberateの設計を要求します。 供給およびテスト ドライブは外的な流れを回します; 支えられた記述、間違い、熱プラグおよび力の損失の回復を点検して下さい。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| SATAカップリング | 10nF ±20%;TXおよびRX |
| 差分ターゲット | 100Ω±10%; ソースフォールバック 90Ω±10% |
| 全長/イントラペア | <6in / <6mil> |
| カウントで推奨 | 推奨 ≤2 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S SATA: 3つのコントローラーおよび共有PHYs · 2-92](/assets/localized/figures/en/2809a71298102cb343df.webp)](/assets/localized/figures/en/2809a71298102cb343df.webp)

中国語オリジナル・PDF 91・2-92

[![RK3588S SATA: 3つのコントローラーおよび共有PHYsの2-93](/assets/localized/figures/en/d37c9fd2b88dbb4ee76b.webp)](/assets/localized/figures/en/d37c9fd2b88dbb4ee76b.webp)

中国語オリジナル・PDF 93・2-93

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S USBとタイプC:コントローラ、PHY、回復](/ja/articles/rk3588s-usb-typec-hardware-design/)
- [RK3588S PCIe:車線、参照時計および供給](/ja/articles/rk3588s-pcie-hardware-design/)
