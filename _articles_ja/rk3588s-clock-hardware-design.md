---
title: RK3588Sクロック:24MHz、32kHzおよびレイアウト
description: RK3588Sクロック:24MHz、32kHzおよびレイアウト。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588Sクロック:24MHz、32kHzおよびレイアウト。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-clock-hardware-design
slug: rk3588s-clock-hardware-design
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
image: /assets/localized/figures/en/545e8221ab28eba2d4dc.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sクロック:24MHz、32kHzおよびレイアウト

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.1;3.4§.1

## 結晶へのマッチの負荷 {#match-load-to-the-crystal}

XOUT24M の 22Ω はドライブを制限します; 任意に XOUT24M と XIN24M 間の 510kΩを変えないで下さい。 水晶CLは12pFを超過してはならない。 説明18pFは参照の水晶に特異的です;C0G/NP0および4パッドの水晶を使用して好ましくCLおよび寄生虫からの実質の負荷を定める。 プローブキャパシタンスも振動に影響します。

## ウェイクアップとPCBを一緒にレビュー {#review-wake-up-and-pcb-together}

24MHzを停止する前に、ウェイクソースの依存関係を確認してください。 低電力パスは、PMU_PVTMまたは外部32.768kHzおよび関連するPMUIO1/2 IOウェイクアップを使用します。 可能な限り同じ側にSoCの近くにクリスタルを配置します。他の信号を水晶/XIN/XOUTの投影から保ち、隣接した地面とステッチガードグラウンドを200〜300milごとに維持します。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| 24MHzの許容 | ≤20ppm |
| 32.768kHzの許容 | ±30ppmの |
| 32kHzの義務周期 | 45–55% |
| 32kHzの広さ | 0.7×VDD ... VDD = PMUIO1 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588Sクロック:24MHz、32kHzとレイアウト・2-1](/assets/localized/figures/en/545e8221ab28eba2d4dc.webp)](/assets/localized/figures/en/545e8221ab28eba2d4dc.webp)

中国語オリジナル・PDF 22・2-1

[![RK3588Sクロック:24MHz、32kHzとレイアウト・3-37](/assets/localized/figures/en/0bcdb790c90ac0383713.webp)](/assets/localized/figures/en/0bcdb790c90ac0383713.webp)

中国語オリジナル・PDF 169・337

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S および CM7S キャリア設計: リソースと検証](/ja/articles/rk3588s-cm7s-carrier-design/)
- [RK3588S リセット、 watchdog および熱保護](/ja/articles/rk3588s-reset-watchdog-hardware/)
