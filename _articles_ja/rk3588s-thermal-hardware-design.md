---
title: RK3588S熱設計:参照の抵抗およびシステム検証
description: RK3588S熱設計:参照の抵抗およびシステム検証。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S熱設計:参照の抵抗およびシステム検証。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-thermal-hardware-design
slug: rk3588s-thermal-hardware-design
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
image: /assets/localized/figures/en/50ce26df0ff335c2650f.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S熱設計:参照の抵抗およびシステム検証

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§4

## シミュレーションはモジュールの温度上昇ではないです {#simulation-is-not-module-temperature-rise}

テーブル4-1は指定のパッケージおよびJEDECのfinite-element PCBモデルから来ます:200×140mm、1.6mm、10の層、脱熱器無し。 CM7S、CM7S キャリア、Sige7S エンクロージャに直接適用しないでください。θJA、θJB、θJC は異なる参照ポイントを使用し、交換可能なヒートシンク入力ではありません。

## 有効な熱道および保護 {#validate-thermal-paths-and-protection}

ダイ・ツー・インターフェイス、ヒートシンク、エンクロージャ、周囲のパス、取り付け圧力、電気絶縁を確認してください。 20-50mm RK3588S/RK806の間隔は、モジュールの内部を変更する指示ではなく、ボード参照です。 実際のBSP熱方針で持続的なワークロード、頻度、温度および適用潜在能力をテストして下さい;保護を不満することは性能を発揮しません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ソースθJA / θJB / θJC | 8.2 / 3.7 / 0.01 °C / W;シミュレーション |
| ソースPCB | 200×140mm;1.6mm;10の層 |
| PMIC-SoC リファレンス・スペーシング | RK3588S–RK806: 20–50mm |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S熱設計:参照の抵抗およびシステム検証・4-1](/assets/localized/figures/en/50ce26df0ff335c2650f.webp)](/assets/localized/figures/en/50ce26df0ff335c2650f.webp)

中国語オリジナル・PDF 230・4-1

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S 電源基板と PDN: 銅、リターン、デカップリング](/ja/articles/rk3588s-power-pcb-pdn-design/)
- [RK3588S ESDとEMI:インターフェイス保護とリターンパス](/ja/articles/rk3588s-esd-emi-hardware-design/)
