---
title: RK3588S DPおよびeDP:共有PHYs、AUXおよびカップリング
description: RK3588S DPとeDP:共有PHY、AUXおよびカップリング。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
excerpt: RK3588S DPとeDP:共有PHY、AUXおよびカップリング。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
translation_key: rk3588s-dp-edp-hardware-design
slug: rk3588s-dp-edp-hardware-design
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
image: /assets/localized/figures/en/37be56fd631aa0732179.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S DPおよびeDP:共有PHYs、AUXおよびカップリング

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.3.8.1;§2.3.8.3;§3.4.3;§3.4.11

## 類似名は同一回路を意味しません {#similar-names-do-not-mean-identical-circuits}

DP0はUSB Type-CでPHYを共有します。 eDPはHDMI TXと共有します。 DPの主なリンクは、100nF、eDPの主なリンク220nF、およびAUX 100nFを使用します。 インピーダンス、カップリング、ピン交換はしないでください。 ケーブル、コネクター、表示入出力、BSPはチャネルのあらゆる部分です。

## TYPEC0の要件とスコープ {#typec0-requirements-and-scope}

インターフェイスが未使用時であっても、TYPEC0_DP0 の3つおよび8.2kΩ、1% REXTを、指定どおり保存します。 eDPは220nFのメインリンクおよび100nF AUXのカップリングを使用します;コネクターおよびケーブルのインピーダンスを点検して下さい。 RK3588Sは1つのDPのコンボを持っています。 残りのTYPEC1かTX1のwordingは秒インターフェイスを確立しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| DP専用/USB-DPインピーダンス | 100Ω / 95Ω; ±10% |
| eDPインピーダンス | 90Ω±10%; 一致ケーブル |
| 主要なリンクのカップリングDP/eDP | 100nF / 220nF / カートン |
| AUXカップリング | スタンダード |
| 全長/イントラペア | <6in / <6mil> |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S DPとeDP:共有PHY、AUXおよびカップリング・2-122](/assets/localized/figures/en/37be56fd631aa0732179.webp)](/assets/localized/figures/en/37be56fd631aa0732179.webp)

中国語オリジナル・PDF 114・2-122

[![RK3588S DPとeDP:共有PHY、AUX、カップリング・2-129](/assets/rk3588s-hardware-series/rk3588s-cn-p119.webp)](/assets/rk3588s-hardware-series/rk3588s-cn-p119.webp)

中国語オリジナル・PDF 119・2-129

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S MIPI ディスプレイ: D-PHY, C-PHY, パネルの統合](/ja/articles/rk3588s-mipi-display-hardware/)
- [RK3588S オーディオハードウェア:I2S、PDM、マイク配列](/ja/articles/rk3588s-audio-hardware-design/)
