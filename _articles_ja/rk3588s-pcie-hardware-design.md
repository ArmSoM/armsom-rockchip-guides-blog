---
title: RK3588S PCIe:車線、参照時計および供給
description: RK3588S PCIe:車線、参照時計および供給。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S PCIe:車線、参照時計および供給。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-pcie-hardware-design
slug: rk3588s-pcie-hardware-design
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
image: /assets/localized/figures/en/72991c9352ea159c3129.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S PCIe:車線、参照時計および供給

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.6;§3.4.4

## PCIe2.0 x1 の設計 {#design-for-pcie20-x1}

RK3588Sの章では、PHY0/2の2つのPCIe2.0 x1 RCコントローラーが、RK3588 PCIe3.0 x4アーキテクチャではなく指定されます。 ページ 95 は PCIe3.0 リファレンスを保持し、ページ-94 は、一緒に動作しないモードについて明確なスコープを欠きます。 同時並行ポートを有望な状態でマッピング図をフォローし、TRMとSDKを確認します。 REFCLK は EP に出力するデフォルトです。

## 信号とフルチャネルの制御 {#control-signals-and-the-full-channel}

CLKREQn/WAKEn は、同じ Mx グループから機能ピンを要求します。 PERSTnはGPIOを使うかもしれません。機能的なPERSTnはグループに一致しなければなりません。 標準スロット制御レベルは3.3Vです、従って要求に応じて翻訳して下さい。 100nFのカップリング、85Ωデータおよび100Ω REFCLKを使用して下さい。 モジュール、コネクターおよびキャリアを一緒に見直して下さい、それから風邪のブート、ターゲット速度、再開および維持された交通をテストして下さい。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| PCIe のコントローラー | 2×PCIe2.0×1 RC |
| PCIeデータインピーダンス | 85Ω ±10% |
| REFCLKインピーダンス | 100Ω ±10% |
| PCIeカップリング | 100nF ±20% |
| データ/REFCLK の修理 | <6mil/<12mil> |
| 全長/ビアス | <6in/推薦された≤2 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S PCIe:車線、参照時計および供給 · 2-94](/assets/localized/figures/en/72991c9352ea159c3129.webp)](/assets/localized/figures/en/72991c9352ea159c3129.webp)

中国語オリジナル・PDF 94・2-94

[![RK3588S PCIe:車線、参照時計および供給 · 2-95](/assets/localized/figures/en/b984a2a1014d2e038198.webp)](/assets/localized/figures/en/b984a2a1014d2e038198.webp)

中国語オリジナル・PDF 96・2-95

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S SATA: 3つのコントローラーと共有PHY](/ja/articles/rk3588s-sata-hardware-design/)
- [RK3588Sカメラ:CSI、D/C PHY、CIF計画](/ja/articles/rk3588s-camera-hardware-design/)
