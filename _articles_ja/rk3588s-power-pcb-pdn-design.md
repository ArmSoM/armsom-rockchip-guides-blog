---
title: RK3588S力PCBおよびPDN:銅、リターンおよびdecoupling
description: RK3588S力PCBおよびPDN:銅、リターンおよびdecoupling。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S力PCBおよびPDN:銅、リターンおよびdecoupling。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-power-pcb-pdn-design
slug: rk3588s-power-pcb-pdn-design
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
image: /assets/localized/figures/en/b9ee73105bea554d0c21.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S力PCBおよびPDN:銅、リターンおよびdecoupling

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§3.4.2

## コンデンサのカウントが十分ではありません {#capacitor-count-is-not-enough}

電流式バック入出力コンデンサのカウントで地面を合わせ、プラスサイドバイスと一致する必要があります。 パーフォレーションを経由した後、効果的な銅幅とボトルネックを調べる。重要な電力接続の熱依存性ネックを避けます。 RK806配置は、距離を最小限に抑えるのではなく、熱分布で短い電力パスのバランスをとります。

## 周波数帯域によるインピーダンスをチェック {#check-impedance-by-frequency-band}

表3-7は1つの普遍的なコンデンサーの価値ではなく、周波数依存のBIG PDNターゲットを、置きます。 モデルは調整装置、平面、ビアス、パッケージおよびコンデンサーESR/ESLを必要とします。 これらは、ArmSoMの結果を測定しない参照勧告です。 負荷ステップの間にドロップおよびリングを測定し、温度、時計および間違いと相関します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ビッグPDN 100kHz-1MHz | ≤0.025Ω |
| ビッグPDN 1-30MHz | ≤0.04Ω |
| ビッグPDN 30-100MHz | ≤0.14Ω |
| 参照の流れ(<1V) | 0.5A; ソース 0.5×0.3mm 一例を経由 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S 力 PCB および PDN: 銅、リターンおよびdecoupling · 3-53](/assets/localized/figures/en/b9ee73105bea554d0c21.webp)](/assets/localized/figures/en/b9ee73105bea554d0c21.webp)

中国語オリジナル・PDF 178・3-53

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S 高速基板: 8GT/s を超えるパッドとビア](/ja/articles/rk3588s-high-speed-pcb-review/)
- [RK3588S 熱設計:参照の抵抗およびシステム検証](/ja/articles/rk3588s-thermal-hardware-design/)
