---
title: 'RK3588S eMMC: クロック、プルアップ、ストロボ'
description: RK3588S eMMC:クロック、プルアップ、ストロボ。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
excerpt: RK3588S eMMC:クロック、プルアップ、ストロボ。 RK3588S回路、PCBの制約および検証をCM7SおよびSige7Sと探検して下さい。
translation_key: rk3588s-emmc-hardware-design
slug: rk3588s-emmc-hardware-design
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
image: /assets/localized/figures/en/2e8609f2b7e56131be4d.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588S eMMC: クロック、プルアップ、ストロボ

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.8;3.4§.12

## V1.2クロック接続を適用 {#apply-the-v12-clock-connection}

表2-5は、RK3588Sと10pFでCLKで0Ωを0点に置き、eMMCで地面に接地します。 D0 および CMD は外部 10kΩ のプルアップを使用します。他のデータは内部のプルアップを使用します。 ストロボは装置で0Ω、予約済み47kΩのプルダウンを取得します。 ひとつのテンプレートを全ての信号に当てはめないでください。コンポーネントの場所の問題。

## 供給とモードの検証 {#validate-supplies-and-mode}

EMMCIOとデバイスデュアルサプライは異なる懸念事項です。正確な部品のためにシーケンシングデバイスを確認します。 サポートリストとLoader/BSPバージョンを確認し、ターゲットモード、コールドブート、持続的な転送とパワーロス回復をテストします。 CM7S eMMCはモジュールに存在します。 交換または外部アクセスは、SoCの描画からの影響を受けないモジュールの文書に従う必要があります。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| CLK | SoCでの0Ω、eMMCの10pF |
| D0 / CMD | 10kΩプルアップ |
| ストロボ | eMMCの0Ω; 予備47kΩのプルダウン |
| PCBのインピーダンス/長さ | 50Ω ±10%/<3.5in |
| クロックデータ不一致 | <120mil> |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588S eMMC:クロック、プルアップ、ストロボ・・・2-21](/assets/localized/figures/en/2e8609f2b7e56131be4d.webp)](/assets/localized/figures/en/2e8609f2b7e56131be4d.webp)

中国語オリジナル・PDF 40・2-21

[![RK3588S eMMC:クロック、プルアップ、ストロボ・・・2-22](/assets/localized/figures/en/4c0086464b1ea91fdeb2.webp)](/assets/localized/figures/en/4c0086464b1ea91fdeb2.webp)

中国語オリジナル・PDF 41・2-22

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S DDRルーティング:長さと遅延マッチング](/ja/articles/rk3588s-ddr-pcb-routing/)
- [RK3588S FSPI フラッシュ: 起動, 供給とマッチング](/ja/articles/rk3588s-fspi-boot-hardware/)
