---
title: RK3588S ESDおよびEMI:インターフェイス保護およびリターン道
description: RK3588S ESDおよびEMI:インターフェイス保護およびリターン道。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S ESDおよびEMI:インターフェイス保護およびリターン道。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-esd-emi-hardware-design
slug: rk3588s-esd-emi-hardware-design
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
image: /assets/localized/figures/en/b78d566d01b36b422b06.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S ESDおよびEMI:インターフェイス保護およびリターン道

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§5;§3.3.4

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

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S ESDおよびEMI:インターフェイス保護およびリターン道/3-36](/assets/localized/figures/en/b78d566d01b36b422b06.webp)](/assets/localized/figures/en/b78d566d01b36b422b06.webp)

中国語オリジナル・PDF 166・3-36

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S 熱設計:参照の抵抗およびシステム検証](/ja/articles/rk3588s-thermal-hardware-design/)
- [RK3588Sアセンブリとストレージ:リフロー、MSL3およびベークレコード](/ja/articles/rk3588s-assembly-storage-design/)
