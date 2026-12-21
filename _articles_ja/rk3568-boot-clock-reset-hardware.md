---
title: RK3568の最低システム:時計、調整、ブートおよびデバッハ
description: RK3568の最小システム:クロック、リセット、ブート、デバッグ — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
translation_key: rk3568-boot-clock-reset-hardware
slug: rk3568-boot-clock-reset-hardware
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige3
tags:
- RK3568
- ハードウェア設計
- PCB
image: /assets/localized/figures/en/cc5eb92bd99dc2865836.webp
excerpt: RK3568の最小システム:クロック、リセット、ブート、デバッグ — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568の最低システム:時計、調整、ブートおよびデバッハ

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §2.1.1–2.1.6;§2.3.2;§3.2.1 · PDF 20–25、72、141–142**

## 回復可能なシステムから始める {#start-with-a-recoverable-system}

24MHz時計、リセット、レール、ブートストレージ、USBをダウンロードし、UARTを1つのチェーンとしてデバッグします。 ソースブートオーダーは、シリアルNOR(FSPI)、シリアルNAND(FSPI)、NAND、eMMC、その後、SDMMC0です。 有効なブートコードが含まれている場合、USB3_OTG0_DP/DM をダウンロードし、VBUSDET も保存します。 USBデータポートを直面しない製品でも、製造と回復パスが必要です。

## ブラインドにローディングをコピーしないでください {#do-not-copy-crystal-loading-blindly}

XOUT24Mシリーズ抵抗は、XOUT24MとXIN24M間の1MΩで電流制限のための22Ωです。 説明18pFは参照の水晶に属します: 実際のCLおよび寄生虫から、好ましくC0G/NP0からコンデンサーを選択します。 1.8Vのアクティブクロックは、XIN24MとXOUT24Mが開きます。 同じ側にSoCに接近し、連続隣接した地面を保持し、投影から他の痕跡を保ちます。参照接地ビア間隔は200〜300milです。

## ブートの前にリセットとストラップを安定化 {#stabilize-reset-and-straps-before-boot}

NPORは、ピン付近の100nFで、アクティブローAH27です。 リセットプルアップをPMUIO1にマッチし、オープンドレインスーパーバイザーを使用します。 ソースは「24MHz、少なくとも4µsで100サイクル」と言います。 100/24MHzはおよそ4.17µsです。 丸めのないサイクル要件を満たします。 FLASH_VOL_SEL は、VCCIO2=1.8V と 0 は 3.3V で 1 台でなければなりません。 SDMMC0_DET=0 は SDMMC0 を選択します。 1 は ARM JTAG を選択します。

## デバッグとスタンバイ境界の明示を保ちましょう {#keep-debug-and-standby-boundaries-explicit}

UART2_RX_M0/TX_M0 に 100Ω抵抗器と TVS を含んだ。 このページ 25 は、バウド率を「1500000M」として印刷します。これは、使用可能なシリアル設定ではなく、ソースの問題として記録されます。 実際の loader/U-Boot の設定を確認してください。 24MHzを解散する前に、ウェイクソースがそれを必要としないことを確認してください。 SARADC_VIN0 10kΩのプルアップを1.8Vに保存します。 LoaderへのRecover-keyエントリは、対応するファームウェアが存在しているに依存し、Somasromで混同されてはならない。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| 24MHz | ±20ppm; 1.8V; ESR ≤40Ω |
| 32.768kHz | ±30ppm; 50%; 0.65×VDD ... VDD + 0.3V (PMUIO2) |
| NPOR | 100×(1/24MHz) ≈4.17µs;100nF |
| FLASH_VOL_SEL | 1 → 1.8V; 0 → 3.3V |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568の最小システム:時計、リセット、ブート、デバッグ - 中国ハードウェアガイド、PDF 20](/assets/localized/figures/en/cc5eb92bd99dc2865836.webp)](/assets/localized/figures/en/cc5eb92bd99dc2865836.webp)

中国語のハードウェアガイド・PDF 20

[![RK3568の最小システム:時計、リセット、ブート、デバッグ - 中国ハードウェアガイド、PDF 22](/assets/localized/figures/en/1d9ae64a8bf7c739ed8c.webp)](/assets/localized/figures/en/1d9ae64a8bf7c739ed8c.webp)

中国語のハードウェアガイド・PDF 22

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 パワーとIOドメイン: RK809-5、離散レールとスタンバイ](/ja/articles/rk3568-power-io-domain-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
