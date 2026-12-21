---
title: RK3588S DDR回路:LPDDR4/4X/5および容量
description: RK3588S DDR回路:LPDDR4/4X/5および容量。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
excerpt: RK3588S DDR回路:LPDDR4/4X/5および容量。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
translation_key: rk3588s-ddr-circuit-design
slug: rk3588s-ddr-circuit-design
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
image: /assets/localized/figures/en/4da722179a66770027d1.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S DDR回路:LPDDR4/4X/5および容量

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.7

## 容量とテンプレートを一緒に選択 {#select-capacity-and-template-together}

V1.2は、チャネルごとの8GBおよび32GBの合計を形作る4つの16ビット チャネルを、記述します。 回路図 32ビット CH0/CH1は、4GB+2GBなどの非等容量を使用することはできません。 これは、他のバリアントやBSP後の記述ではなく、ガイドバージョンのスコープです。 メモリー部分、パッケージ、ファームウェア、テンプレートをセットとして確認します。

## 電圧とマッピングはラベル変更ではなく {#voltage-and-mapping-are-not-label-changes}

32ビットのデバイスは、ポイントツーポイントDQ/CAを使用します。 互換性のあるテンプレートは、R3809とOMits R3808 for LPDDR4に適合し、これをリバースするLPDDR4X。 これらの指定者は、ソーステンプレートに属し、別の回路図のネットを確認します。 LPDDR5は、独自のWCK、マッピング、供給を必要としています。 CM7Sは、キャリアの仕事を移すDDRを統合し、電力、インターフェイスおよび冷却を入力します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| V1.2 バス | 4×16bit =64bit |
| V1.2 アドレス | 8GB/チャンネル; 32GB合計 |
| CH0 / CH1 | 等量容量 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S DDR回路:LPDDR4/4X/5および容量・2-12](/assets/localized/figures/en/4da722179a66770027d1.webp)](/assets/localized/figures/en/4da722179a66770027d1.webp)

中国語オリジナル・PDF 35・2-12

[![RK3588S DDR回路:LPDDR4/4X/5および容量・2-18](/assets/localized/figures/en/161a0f5879d29f5f9bf3.webp)](/assets/localized/figures/en/161a0f5879d29f5f9bf3.webp)

中国語オリジナル・PDF 38・2-18

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S と RK806: シングルとデュアル PMIC のパワーツリー](/ja/articles/rk3588s-rk806-pmic-design/)
- [RK3588S DDRルーティング:長さと遅延マッチング](/ja/articles/rk3588s-ddr-pcb-routing/)
