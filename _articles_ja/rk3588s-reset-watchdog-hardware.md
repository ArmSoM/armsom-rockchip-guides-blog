---
title: RK3588Sのリセット、watchdogおよび熱保護
description: RK3588Sは、監視犬および熱保護を調節しました。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
excerpt: RK3588Sは、監視犬および熱保護を調節しました。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。
translation_key: rk3588s-reset-watchdog-hardware
slug: rk3588s-reset-watchdog-hardware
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
image: /assets/localized/figures/en/8de503ba6508cd956b31.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sのリセット、watchdogおよび熱保護

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.2;3.4§1

## 起動遅延とは、パルス幅が分離されます。 {#pulse-width-is-separate-from-startup-delay}

V42のNPOR_uは、低速で動作します。 ガイドは、24MHzの100サイクルを規定し、少なくとも4μs。 100/24MHz≈4.167μs、つまり4.000μsが不足しています。 ピンの周りに100nFを配置し、PMUIO1_1V8まで引きます。 最後のレールが安定した後、リセットを解放する前に≥1msを待ってから別の要件です。

## リセットネットワーク全体を有効にします {#validate-the-whole-reset-network}

RK806-1/2は起動の遅れの後でRESETBを解放します;操作の間にそれ低い引きか睡眠は力のシーケンシングを繰り返します。 watchdog と 7 つの TSADC 温度モジュールもリセット保護に参加します。 再設定、レール、UARTを一緒に観察します。 ボタン→ TVS→100Ω→フィルター→CPU/PMIC、DC/DC、金属コネクターおよび端から離れた残っていることを確認し。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| NPOR_u | V42;活動的な低い |
| 最小リセット | 100サイクル@24MHz ≈4.167μs |
| フィルター コンデンサー | スタンダード |
| プルアップ | PMUIO1_1V8 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S リセット、 watchdog および熱保護 ・ 2-3](/assets/localized/figures/en/8de503ba6508cd956b31.webp)](/assets/localized/figures/en/8de503ba6508cd956b31.webp)

中国語オリジナル・PDF 24・2-3

[![RK3588S リセット、 watchdog および熱保護 · 2-5](/assets/localized/figures/en/f225692d83a8a4ecf86c.webp)](/assets/localized/figures/en/f225692d83a8a4ecf86c.webp)

中国語オリジナル・PDF 25・2-5

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588Sクロック:24MHz、32kHzとレイアウト](/ja/articles/rk3588s-clock-hardware-design/)
- [RK3588S 起動と回復: マスクローム, JTAG と UART](/ja/articles/rk3588s-boot-debug-hardware/)
