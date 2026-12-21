---
title: RK3568高速拡張:USB、SATA、PCIeのmuxingおよび時計
description: RK3568高速拡張:USB、SATA、PCIeのマウジングとクロック — ソースベースの回路、インターフェイス制約、PCBおよび検証境界。
translation_key: rk3568-usb-sata-pcie-hardware
slug: rk3568-usb-sata-pcie-hardware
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
image: /assets/localized/figures/en/0c45e741d4f64656ad87.webp
excerpt: RK3568高速拡張:USB、SATA、PCIeのマウジングとクロック — ソースベースの回路、インターフェイス制約、PCBおよび検証境界。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568高速拡張:USB、SATA、PCIeのmuxingおよび時計

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §2.3.4–2.3.8 · EN PCB §1.1–1.6**

## PHY 割り当て行列を最初に描画する {#draw-the-phy-allocation-matrix-first}

MULTI_PHY0はUSB3 OTG0かSATA0を選びます。 MULTI_PHY1はUSB3 HOST1、SATA1またはQSGMII/SGMIIを選びます。 MULTI_PHY2はPCIe2.0、SATA2またはQSGMII/SGMIIを選択します。 コントローラのカウントは、使用可能なポートを同時に追加することはできません。 ペアUSB3 SuperSpeedは、その規定のUSB2 PHY; OTG0 DP /DMとVBUSDETはファームウェアのダウンロードパスのままです。

## PCIe2 と PCIe3 は異なるクロックの指示を持っています {#pcie2-and-pcie3-have-different-clock-directions}

PCIe2.0はx1 RCです。出力するREFCLKのデフォルトは入力できます。 PCIe3.0はx2 RC、x2 EPまたは2 x1 RCポートとして構成される2車線のPHYを備えています。 そのREFCLKは入力専用で、PCIe3.0準拠のHCSLソースが必要です。 機能 CLKREQn/WAKEn ピンと 1 つのインターフェイスごとの M0/M1/M2 グループを使用して下さい。 PERSTnはGPIOであるかもしれません。機能的なPERSTnはグループに一致しなければなりません。 標準的なスロット制御は3.3Vであり、IOドメインに一致しなければなりません。

## インターフェイスによるカップリングおよびインピーダンスの管理 {#manage-coupling-and-impedance-by-interface}

英語版のPCBのソースは、USB3 TX 100nF、SATA TX/RX 10nF、PCIe2 TX 100nFとPCIe3 TX 220nF、すべての±20%、好ましい0201を仕様しています。 USBデータでは、90Ω±10%、SATA 100Ω±10%、PCIeデータ85Ω±10%、PCIe REFCLK 100Ω±10%を使用しています。 ユニバーサル「全速対100Ω」ルールが誤りです。 コネクター、ビアス、コンデンサー、フルチャンネルの損失など、PCIe3 にポストレイトシミュレーションが推奨されます。

## 実際のインターフェイスの組み合わせを検証 {#validate-the-real-interface-combination}

制御装置、PHY、クロック、IOグループ、電力およびDTSのマトリックスを熱する、ターゲットレート、中断/再開および持続移動テスト。 ソースは、ポートマルチプライヤーを介してSATAポートあたり5台のデバイスをリストします。これは任意のドライバや拡張ボードを修飾しません。 そのPCIeテーブルは、「最大対面スキュー<6inches」と言います。 正確なマッチングターゲットとして扱うことなく、このソースワーディングを保持します。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| USB3 | 90Ω±10%; <12mil> <6in; 100nF±20% |
| SATA3 | 100Ω±10%; <12mil> <6in; 10nF±20% |
| PCIe2の特長 | 85Ω±10%; <12mil> <6in; 100nF±20% |
| PCIe3の特長 | 85Ω±10%; <12mil> <6in; 220nF±20% |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568高速拡張:USB、SATA、PCIeのマウジングとクロック - 中国ハードウェアガイド、PDF 74](/assets/localized/figures/en/0c45e741d4f64656ad87.webp)](/assets/localized/figures/en/0c45e741d4f64656ad87.webp)

中国語のハードウェアガイド・PDF 74

[![RK3568高速拡張:USB、SATA、PCIeのマウジングとクロック — 中国ハードウェアガイド、PDF 80](/assets/rk3568-hardware-series/rk3568-cn-p80.webp)](/assets/rk3568-hardware-series/rk3568-cn-p80.webp)

中国語のハードウェアガイド・PDF 80

[![RK3568高速拡張:USB、SATA、PCIeのマウジングとクロック - 中国ハードウェアガイド、PDF 88](/assets/localized/figures/en/f1f220d19a660a508e3f.webp)](/assets/localized/figures/en/f1f220d19a660a508e3f.webp)

中国語のハードウェアガイド・PDF 88

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 ブートストレージ: eMMC、FSPI、NAND、SDMMC回路](/ja/articles/rk3568-storage-emmc-fspi-sdmmc-hardware/)
- [RK3568 イーサネット ハードウェア:デュアル GMAC、RGMIIおよびQSGMII](/ja/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
