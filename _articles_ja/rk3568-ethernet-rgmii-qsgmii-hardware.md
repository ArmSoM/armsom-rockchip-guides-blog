---
title: RK3568のイーサネット ハードウェア:二重GMAC、RGMIIおよびQSGMII
description: RK3568のイーサネット ハードウェア:二重GMAC、RGMIIおよびQSGMII — ソース ベースの回路、インターフェイス制約、PCBおよび検証境界。
translation_key: rk3568-ethernet-rgmii-qsgmii-hardware
slug: rk3568-ethernet-rgmii-qsgmii-hardware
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
image: /assets/localized/figures/en/e0e01aac2112038d5d2f.webp
excerpt: RK3568のイーサネット ハードウェア:二重GMAC、RGMIIおよびQSGMII — ソース ベースの回路、インターフェイス制約、PCBおよび検証境界。
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568のイーサネット ハードウェア:二重GMAC、RGMIIおよびQSGMII

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

**CN V1.1 §2.3.6;§2.3.12;§3.2.22 · EN PCB§1.8;1.19**

## 分離したMAC、PHSおよびインターフェイス・モード {#separate-macs-phys-and-interface-modes}

RK3568 に 2 つの GMACs があります: RGMII は 10/100/1000Mbps、RMII 10/100Mbps を支えます。 QSGMIIはプロトコルで4つのポートを運ぶことができますが、このチップはMAC2つしかないので、ガイドは2つのイーサネットポートに明示的に制限します。 シリアルQSGMII/SGMIIはIOベースRGMII/RMIIでMACリソースを共有し、そのPCSはMULTI_PHY1またはMULTI_PHY2の両方を選択していません。

## RTL8211Fの例は普遍的ではありません {#the-rtl8211f-example-is-not-universal}

ソース例では、RTL8211F/FI リセットは、近くの 100nF で 3.3V 専用です。 RSETは2.49kΩ、1%です。MDIOは推奨外面1.5〜1.8kΩのプルアップを使用します。 異なる PHY は、リセット、レール、ストラップ、クロック、内部遅延およびトランスセンターのタップの新しいレビューが必要です。 フットプリントに対するRJ45タブの上下ピンの向きをチェックし、その輪郭だけではありません。

## 隔離とタイミングを合わせる {#check-timing-together-with-isolation}

RGMII TX データ/enable を TXCLK および RXCLK に別々に一致させて下さい。 英語版のPCBガイドでは、<120milの不一致、<5inの長さと50Ω±10%のシングルエンドインピーダンスを仕様しています。TXとRXは1つのマッチンググループではありません。 QSGMII/SGMIIは100Ω±10%、慣行<12milの長さ<6inおよび参照100nF±20%のカップリングを使用します。 トランスのキーアウト、分離およびサージのリターン・パスを見直して下さい。 保護例はシステム認証結果ではありません。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| GMAC | 2 |
| QSGMII / SGMII | 5Gbps / 1.25Gbps |
| RGMII | 50Ω±10%; <120mil> <5in |
| RTL8211F/FI RSETの特長 | 2.49kΩ ±1% |
| MDIO | 1.5～1.8kΩ プルアップ |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568のイーサネット ハードウェア:二重GMAC、RGMIIおよびQSGMII —中国のハードウェア ガイド、PDF 82](/assets/localized/figures/en/e0e01aac2112038d5d2f.webp)](/assets/localized/figures/en/e0e01aac2112038d5d2f.webp)

中国語のハードウェアガイド・PDF 82

[![RK3568のイーサネット ハードウェア:二重GMAC、RGMIIおよびQSGMII —中国のハードウェア ガイド、PDF 126](/assets/localized/figures/en/8987acd50c866165f594.webp)](/assets/localized/figures/en/8987acd50c866165f594.webp)

中国語のハードウェアガイド・PDF 126

[![RK3568のイーサネット ハードウェア:二重GMAC、RGMIIおよびQSGMII —中国のハードウェア ガイド、PDF 187](/assets/localized/figures/en/5ebb7808f93295d98311.webp)](/assets/localized/figures/en/5ebb7808f93295d98311.webp)

中国語のハードウェアガイド・PDF 187

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 高速拡張:USB、SATA、PCIeのマッシングとクロック](/ja/articles/rk3568-usb-sata-pcie-hardware/)
- [RK3568 ディスプレイとカメラ: VOP、MIPI、HDMI、パワー](/ja/articles/rk3568-display-camera-hardware/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
