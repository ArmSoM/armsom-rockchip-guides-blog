---
title: RK3568のブートの貯蔵:eMMC、FSPI、NANDおよびSDMMC回路
description: 'RK3568 ブートストレージ: eMMC、FSPI、NAND、SDMMC回路 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。'
translation_key: rk3568-storage-emmc-fspi-sdmmc-hardware
slug: rk3568-storage-emmc-fspi-sdmmc-hardware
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
image: /assets/localized/figures/en/8ff50f4845dc0ce13337.webp
excerpt: 'RK3568 ブートストレージ: eMMC、FSPI、NAND、SDMMC回路 — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568のブートの貯蔵:eMMC、FSPI、NANDおよびSDMMC回路

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §2.1.8–2.1.10;§2.3.1 · EN PCB §1.11–1.15**

## 共有ピンは、ブート設計を決定する {#shared-pins-determine-the-boot-design}

eMMC、NANDおよびFSPIはインターフェイス資源を共有します。 VCCIO2 と FLASH_VOL_SEL は、電源アップ前に同意しなければなりません。ソフトウェアの修正ブートが遅れすぎます。 ガイドは、eMMC 4.41/4.51/5.0/5.1、1/4/8ビットモードとHS200をリストします。 実際のデバイス、ローダー、BSP でサポートされているモードを選択します。 複数のフットプリントレイアウトは、ネット名にマッチするだけでなく、ブランチとアンポスチュレートレビューを必要とします。

## 抵抗器、プルアップおよび回復 {#resistors-pull-ups-and-recovery}

eMMC D0とCMDは、外部10kΩのプルアップを使用し、CLKはSoCで22Ω、データストロボはeMMCで0Ω、47kΩプルダウンの規定を持っています。 FSPI D2/D3 は 10kΩ のプルアップおよび CLK 22Ω を使用します; フラッシュおよび VCCIO2 は供給を共有します。 ソースは、Somasrom のサービスのみのテストポイント ブートの抑制についても説明しています。IO が破損する可能性があるため、検出と定期的な使用に対して警告の後に短いリリースが必要です。 通常のローダーのダウンロードパスを最初に保存します。

## SDカードの電源は信号電圧と異なる {#sd-card-power-differs-from-signal-voltage}

ブートキャパブル SDMMC0 は、 VCCIO3. SDMMC1 デフォルトはSDIO Wi-Fiに VCCIO4 システム起動ソースではありません。 ソースコントローラーの制限はあります 200MHz のための SDMMC0 /1 と 150MHz のための SDMMC2 . . . SDカードVDDは、 3.3V; SD3 .0 操作は IO ドメインを IO ドメインから切り替わります 3.3V に へ へ へ 1.8V 交渉の後で。 ESDのキャパシタンスは <1pF です SD3 .0、9pFにリラックス SD2 .0. .0. の IOスイッチングカードの電源を切り替えて混乱させないでください。

## 速度ターゲットをPCBの制約に翻訳 {#translate-speed-targets-into-pcb-constraints}

上記1つのバスは、英語PCBテーブル50Ω±10%を指定します。 eMMC データ・ツー・クロックの不一致は <120mil の長さ <4in;FSPI の不一致 <200mil および長さ <4in。 SDIO/SDMMCの不一致は <120mil の、長さ <6in の <50Mbps および <4in の 50Mbps を上回ります。 ソースユニット Mbps は、無声に MHz に変更されません。 ターゲット速度、デバイスバリエーション、パワー損失回復、および持続的なIOをテストします。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| eMMC CLK/D0/CMD | 22Ω/10kΩプルアップ/10kΩプルアップ |
| FSPI CLK/D2/D3 | 22Ω/10kΩプルアップ/10kΩプルアップ |
| eMMC/FSPIの長さ | <4in / <4in |
| SDMMC0/1 / SDMMC2 | ≤200MHz / ≤150MHz |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568のブートの貯蔵:eMMC、FSPI、NANDおよびSDMMC回路—中国のハードウェア ガイド、PDF 38](/assets/localized/figures/en/8ff50f4845dc0ce13337.webp)](/assets/localized/figures/en/8ff50f4845dc0ce13337.webp)

中国語のハードウェアガイド・PDF 38

[![RK3568のブートの貯蔵:eMMC、FSPI、NANDおよびSDMMC回路—中国のハードウェア ガイド、PDF 41](/assets/localized/figures/en/0cc49a791422ffdfb809.webp)](/assets/localized/figures/en/0cc49a791422ffdfb809.webp)

中国語のハードウェアガイド・PDF 41

[![RK3568ブートストレージ:eMMC、FSPI、NANDおよびSDMMC回路 - 中国ハードウェアガイド、PDF 68](/assets/localized/figures/en/745be56fb19e5159f21a.webp)](/assets/localized/figures/en/745be56fb19e5159f21a.webp)

中国語のハードウェアガイド・PDF 68

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 DDR設計:デバイス、トポロジー、ECCおよびルーティング制約](/ja/articles/rk3568-ddr-topology-routing/)
- [RK3568 高速拡張:USB、SATA、PCIeのマッシングとクロック](/ja/articles/rk3568-usb-sata-pcie-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
