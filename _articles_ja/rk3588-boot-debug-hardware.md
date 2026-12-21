---
title: 'RK3588のブートおよび回復: マスクローム、JTAGおよびUART'
description: 'RK3588のブートおよび回復: マスクローム、JTAGおよびUART。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
excerpt: 'RK3588のブートおよび回復: マスクローム、JTAGおよびUART。 RK3588回路、PCB制約、およびAIM7、Sige7およびLM7との検証を探検して下さい。'
translation_key: rk3588-boot-debug-hardware
slug: rk3588-boot-debug-hardware
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- AIM7
- Sige7
- LM7
tags:
- RK3588
- ハードウェア設計
- AIM7
- Sige7
- LM7
image: /assets/rk3588-hardware-series/rk3588-en-p31.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3588-hardware-v13-20261109 -->

# RK3588のブートおよび回復: マスクローム、JTAGおよびUART

SoCボードとキャリアのレビューのための中国および英語のRK3588ハードウェア設計ガイドV1.3 (2023-02-13)に基づいて、。 AIM7 および LM7 キャリアはモジュールのインタフェース定義に従わなければなりません; Sige7 はソフトウェアおよび周辺検証のための開始ポイントを提供します。 SoC の機能は、ボードコネクタリストではありません。 SDK/BSP、カーネル、ボードリビジョン、ファームウェアの検証 値は、ArmSoMハードウェア測定ではなく、ソース参照です。

**RK3588ハードウェア設計ガイドV1.3(2023-02-13)、EN**・§2.1.4–2.1.6;§2.3.2

## 使用可能な回復パスをキープ {#keep-a-usable-recovery-path}

AM16のSARADC_IN0_BOOTはブートの選択に専念しています;LEVEL1はSomasromを選びます。 ダウンロード用USB2.0 OTG0を保持します。 ブートROMは、PCIe SSDから直接起動しません。FSPIフラッシュコードは、最初にPCIeを初期化し、SSDシステムを読み込む。 NVMe の OS は、ROM NVMe の起動をネイティブにしません。

## デバッグとデフォルトプルアップを保存 {#preserve-debug-and-default-pull-ups}

SDMMC_DETは、リセット終了前に安定しなければなりません:SDMMCの低, ARM JTAGの高. デフォルトを UART2_M0 に 1500000bps でログ化します。RX/TX 100Ω 抵抗器と TVS を保持します。 SARADC_IN1 10kΩのプルアップは、未定義の回復入力を避けます。 モジュールユーザーは、SOC ボールポジションを使用するのではなく、コネクターピンとレベルをチェックする必要があります。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| ブート ピン | SARADC_IN0_BOOT / AM16 |
| デリバリー | UART2_M0/1500000bpsの特長 |
| SDMMC_DET | 0:SDMMC; 1: ARM JTAG |
| 回復プルアップ | SARADC_IN1: 10kΩ |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3588のブートおよび回復: マスクローム、JTAGおよびUART ·2-6](/assets/rk3588-hardware-series/rk3588-en-p31.webp)](/assets/rk3588-hardware-series/rk3588-en-p31.webp)

オリジナル・PDF 31・2-6

[![RK3588ブートと回復:マスクローム、JTAGとUART·2-10](/assets/rk3588-hardware-series/rk3588-en-p34.webp)](/assets/rk3588-hardware-series/rk3588-en-p34.webp)

英語オリジナル・PDF 34・2-10

## ArmSoM開発パス {#armsom-development-path}

AIM7は、コンピュートモジュールキャリア開発、LM7ターゲットLGAモジュールの統合、Sige7は初期ソフトウェアおよび周辺評価をサポートしています。 モジュールでは、どの供給物、DDRおよびブート回路が既に統合されているかをキャリアの設計前に識別します。 SoC 参照回路を非必須に複製しないでください。 コネクター、露出されたインターフェイス、電圧およびシステム サポートのためのプロダクト文書に続いて下さい。

- [ArmSoM AIM7](https://www.armsom.org/aim7)・[AIM7 Docs](https://docs.armsom.org/armsom-aim7)
- [ArmSoM Sige7](https://www.armsom.org/sige7)・[Sige7 Docs](https://docs.armsom.org/armsom-sige7)
- [ArmSoM LM7](https://www.armsom.org/lm7)・[LM7 Docs](https://docs.armsom.org/armsom-lm7)

## 続きを読みます {#continue-reading}

- [RK3588 ハードウェア設計:30件](/ja/articles/rk3588-hardware-design-series/)
- [RK3588 リセット、 watchdog および熱保護](/ja/articles/rk3588-reset-watchdog-hardware/)
- [RK3588 レール: 起動要件と未使用 PHYs](/ja/articles/rk3588-power-rail-planning/)
