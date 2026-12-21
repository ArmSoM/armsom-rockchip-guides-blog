---
title: 'RK3588Sのブートおよび回復: マスクローム、JTAGおよびUART'
description: 'RK3588Sのブートおよび回復: マスクローム、JTAGおよびUART。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
excerpt: 'RK3588Sのブートおよび回復: マスクローム、JTAGおよびUART。 RK3588S回路、PCB制約、およびCM7SおよびSige7Sとの検証を調べます。'
translation_key: rk3588s-boot-debug-hardware
slug: rk3588s-boot-debug-hardware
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
image: /assets/localized/figures/en/e7c14b11f574a0429971.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588s-hardware-v12-20261109 -->

# RK3588Sのブートおよび回復: マスクローム、JTAGおよびUART

回路およびPCBレビューのための中国RK3588Sハードウェア設計ガイドV1.2 (2023-12-14)に基づく。 CM7S キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7S はソフトウェアおよび周辺評価を支えます。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェア、マルチプレックスを検証します。 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588Sハードウェア設計ガイドV1.2(2023-12-14)、CN**・§2.1.4–2.1.6;§2.3.2

## 使用可能な回復パスをキープ {#keep-a-usable-recovery-path}

AW15のSARADC_IN0_BOOTはブートの選択に専念しています;LEVEL1はSomasromを選びます。 ダウンロード用USB2.0 OTG0を保持します。 ブートROMは、PCIe SSDから直接起動しません。FSPIフラッシュコードは、最初にPCIeを初期化し、SSDシステムを読み込む。 NVMe の OS は、ROM NVMe の起動をネイティブにしません。

## デバッグとデフォルトプルアップを保存 {#preserve-debug-and-default-pull-ups}

SDMMC_DETは、リセット終了前に安定しなければなりません:SDMMCの低, ARM JTAGの高. デフォルトを UART2_M0 に 1500000bps でログ化します。RX/TX 100Ω 抵抗器と TVS を保持します。 SARADC_IN1 10kΩのプルアップは、未定義の回復入力を避けます。 モジュールユーザーは、SOC ボールポジションを使用するのではなく、コネクターピンとレベルをチェックする必要があります。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ブート ピン | SARADC_IN0_BOOT / AW15 |
| デリバリー | UART2_M0/1500000bpsの特長 |
| SDMMC_DET | 0:SDMMC; 1: ARM JTAG |
| 回復プルアップ | SARADC_IN1: 10kΩ |

## ソース図 {#source-figures}

対応する英語ガイドがこのバッチに見つかりませんでした。 中国語のソーススクリーンショットをローカライズしたキャプションで4つのエディションが利用できます。 完全な解像度の画像を開きます。 記事のテキストとパラメータテーブルはコピー可能になります。 ページの参照は、物理的なPDFページです。

[![RK3588Sのブートおよび回復: マスクローム、JTAGおよびUART ·2-6](/assets/localized/figures/en/e7c14b11f574a0429971.webp)](/assets/localized/figures/en/e7c14b11f574a0429971.webp)

中国語オリジナル・PDF 26・2-6

[![RK3588Sブートと回復:マスクローム、JTAGとUART·2-10](/assets/localized/figures/en/7cb1376ed0444d5519d7.webp)](/assets/localized/figures/en/7cb1376ed0444d5519d7.webp)

中国語オリジナル・PDF 29・2-10

## ArmSoM開発パス {#armsom-development-path}

CM7Sはカスタムキャリアをサポートしています:最初に、モジュールに既に統合された供給、DDRおよびブート回路を識別し、そしてコネクターの外側の設計。 Sige7Sはソフトウェアおよび周辺評価のための開始ポイントを提供します。 両製品については、関連するリビジョンに対して、露出したインタフェース、ピン代入、レベル、システムイメージ、冷却を検証します。 チップ参照回路図は製品配線図ではありません。

- [ArmSoM CM7S](https://www.armsom.org/cm7s)・[CM7S Docs](https://docs.armsom.org/armsom-cm7s)
- [ArmSoM Sige7S](https://www.armsom.org/sige7s)・[Sige7S Docs](https://docs.armsom.org/armsom-sige7s)

## 続きを読みます {#continue-reading}

- [RK3588S ハードウェア設計:30件](/ja/articles/rk3588s-hardware-design-series/)
- [RK3588S リセット、 watchdog および熱保護](/ja/articles/rk3588s-reset-watchdog-hardware/)
- [RK3588S レール: 起動要件と未使用 PHYs](/ja/articles/rk3588s-power-rail-planning/)
