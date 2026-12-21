---
title: RK3588Sの積み重ねおよびfanout:HDIは穴を通してversusをversus
description: RK3588Sの積み重ねおよびfanout:HDIは穴を通してversusをversus。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588Sの積み重ねおよびfanout:HDIは穴を通してversusをversus。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-pcb-stackup-fanout
slug: rk3588s-pcb-stackup-fanout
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
image: /assets/localized/figures/en/074630295292d5e11b94.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sの積み重ねおよびfanout:HDIは穴を通してversusをversus

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§3.1–3.2

## 参照は両方とも第2次HDIを使用します {#both-references-use-second-order-hdi}

RK3588Sガイドは10層と8層の2次HDIを提示します。RK3588 8層の貫通穴例ではありません。 参照の厚さは1.6mmです;信号を地面に隣接し、積み重ねの対称性保ちます。 147ページは、8層積層スタックL9の下部を誤って呼び出します。 そのラベルをコピーするのではなく、図とファブリケータースタックをチェックします。

## キャリアルーティングからBGAを分離 {#separate-bga-escape-from-carrier-routing}

外側の2つのボール列はトップレイヤーをエスケープできます。高速なインターフェースへの移行を最小限に抑えます。 実際の幅、マイクロビア、織られたビアスおよび反パッドは製作およびインピーダンスの計算によって決まります。 CM7S キャリアは、RK3588S BGA エスケープを複製するのではなく、モジュールコネクタからルーティングします。 結合されたモジュール、コネクターおよびキャリア チャネルを見直して下さい。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| リファレンス・スタッカップ | 10層/8層2次注文HDI |
| 板厚例 | 1.6mm |
| ルーティング長さスコープ | PCB +ビア+パッケージ |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588Sの積み重ねおよびfanout:HDIは穴を通る/3-1をversus](/assets/localized/figures/en/074630295292d5e11b94.webp)](/assets/localized/figures/en/074630295292d5e11b94.webp)

中国語オリジナル・PDF 147・3-1

[![RK3588Sの積み重ねおよびfanout:HDIは穴を通る・ 3-3をversus](/assets/rk3588s-hardware-series/rk3588s-cn-p148.webp)](/assets/rk3588s-hardware-series/rk3588s-cn-p148.webp)

中国語オリジナル・PDF 148・3-3

[![RK3588Sの積み重ねおよびfanout:HDIは穴を通る・3-5をversus](/assets/localized/figures/en/44a0956bdd4eb8b7772a.webp)](/assets/localized/figures/en/44a0956bdd4eb8b7772a.webp)

中国語オリジナル・PDF 149・3-5

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S UART, SPI, CAN, I2C, PWM割り当て](/ja/articles/rk3588s-serial-control-hardware/)
- [RK3588S 高速基板: 8GT/s を超えるパッドとビア](/ja/articles/rk3588s-high-speed-pcb-review/)
