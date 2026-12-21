---
title: RK3588S DDRルーティング:長さと遅延マッチング
description: RK3588S DDRルーティング:長さと遅延マッチング。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588S DDRルーティング:長さと遅延マッチング。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-ddr-pcb-routing
slug: rk3588s-ddr-pcb-routing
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
image: /assets/localized/figures/en/17b5d4e3f26ab06694ca.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S DDRルーティング:長さと遅延マッチング

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§3.4.2.14

## RK3588Sルーティングテーブルを使用する {#use-the-rk3588s-routing-tables}

表3-13、3-14および3-15の§3.4.2.14カバーLPDDR5、LPDDR4XおよびLPDDR4。 それらの長さの制約は、10層HDI参照で内部層のルーティングを仮定します。 16psルールを異なるRK3588ガイドから8層のスルーホールボードにインポートしないでください。 DQ/DM ターゲット 45Ω、アドレス/制御 50Ω および差動の組 90Ω、すべての ±10%。

## バイトグループと間隔を定義する {#define-byte-groups-and-spacing}

LPDDR5 のため、同じバイト DQ/DM に DQS/WCLK の不一致は ≤25mil の CLK ≤40mil へのアドレス/制御、対の不一致 ≤5mil および DQS/WCLK への CLK ≤200mil です。 LPDDR4XはDQSとCLKの間の≤250milを可能にします。 データの間隔は少なくとも2倍のトレース幅です。データにストロボができれば3回、少なくとも2回。 トレーニングログ、温度、ターゲット頻度のストレスと繰り返しコールドブートで検証します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| LPDDR5 DQ/DMインピーダンス | 45Ω ±10% |
| LPDDR5アドレス/制御 | 50Ω ±10% |
| LPDDR5の差動ターゲット | 90Ω ±10% |
| 不正なマッチをバイト | DQ/DM ↔ DQS/WCLK:≤25mil |
| アドレスの不一致 | ≤40mil |
| 差異的な不一致 | ≤5mil |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S DDRルーティング:長さと遅延マッチング・3-85](/assets/localized/figures/en/17b5d4e3f26ab06694ca.webp)](/assets/localized/figures/en/17b5d4e3f26ab06694ca.webp)

中国語オリジナル・PDF 200・3-85

[![RK3588S DDRルーティング:長さと遅延マッチング・3-91](/assets/localized/figures/en/e98a377c14e581138ca4.webp)](/assets/localized/figures/en/e98a377c14e581138ca4.webp)

中国語オリジナル・PDF 203・3-91

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S DDR回路:LPDDR4/4X/5および容量](/ja/articles/rk3588s-ddr-circuit-design/)
- [RK3588S eMMC:時計、プルアップ、ストロボ](/ja/articles/rk3588s-emmc-hardware-design/)
