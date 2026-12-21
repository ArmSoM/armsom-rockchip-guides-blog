---
title: RK3588SおよびRK806:単一および二重PMIC力木
description: RK3588SとRK806:シングルとデュアルPMICパワーツリー。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
excerpt: RK3588SとRK806:シングルとデュアルPMICパワーツリー。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
translation_key: rk3588s-rk806-pmic-design
slug: rk3588s-rk806-pmic-design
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
image: /assets/localized/figures/en/beb0e28f882f7793981c.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588SおよびRK806:単一および二重PMIC力木

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.2.3–2.2.5

## 完全な参照を選択 {#select-the-complete-reference}

RK806-2とRK806-1のデュアルプラス外部供給は、異なるアーキテクチャであり、一つのチップが削除された設計ではありません。 出力割り当て、デフォルト、シーケンシング、制御バス、睡眠およびリセットを一緒に移行します。 PMIC 2.7-5.5V入力はArmSoMボードの入力仕様ではありません。

## 同期とレイアウト {#synchronization-and-layout}

EXT_ENはマスター/スレーブを割り当てます; SYNC/SYNC_CLKは示されるように接続されるVDC/PWRON/RESETとデュアル デザインを同期させます。 シングルPMICは、SYNC/SYNC_CLKでマスターモードを使用します。 電流の高いパスとコンデンサーの接地ループを優先し、熱濃度を管理します。 温度を一定に保つことで、最大電流は連続定格ではありません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| RK806入力 | 2.7–5.5V |
| パッケージ | 7×7mm QFN68 |
| デュアルリファレンス | RK806-2 |
| シングルリファレンス | RK806-1 +外部供給 |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588SとRK806:シングルとデュアルPMICパワーツリー・2-58](/assets/localized/figures/en/beb0e28f882f7793981c.webp)](/assets/localized/figures/en/beb0e28f882f7793981c.webp)

中国語オリジナル・PDF 70・2-58

[![RK3588SとRK806:シングルとデュアルPMICパワーツリー・2-61](/assets/localized/figures/en/80c5f132a1200296fac2.webp)](/assets/localized/figures/en/80c5f132a1200296fac2.webp)

中国語オリジナル・PDF 73・2-61

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S 電源シーケンシング:RESETn,S0/S3](/ja/articles/rk3588s-power-sequencing-design/)
- [RK3588S DDR回路:LPDDR4/4X/5および容量](/ja/articles/rk3588s-ddr-circuit-design/)
