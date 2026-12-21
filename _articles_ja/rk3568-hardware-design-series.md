---
title: RK3568のハードウェア設計:10回路、PCBおよび生産のトピック
description: 'RK3568のハードウェア設計: 10 回路、PCB および生産のトピック — ソースコードベースの回路、インターフェイス制約、PCB および検証境界。'
translation_key: rk3568-hardware-design-series
slug: rk3568-hardware-design-series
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
image: /assets/rk3568-hardware-series/rk3568-cn-p20.webp
excerpt: 'RK3568のハードウェア設計: 10 回路、PCB および生産のトピック — ソースコードベースの回路、インターフェイス制約、PCB および検証境界。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568のハードウェア設計:10回路、PCBおよび生産のトピック

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

## デザイントピックを選択する {#choose-a-design-topic}

1. [RK3568 最小システム:クロック、リセット、ブート、デバッグ](/ja/articles/rk3568-boot-clock-reset-hardware/)
2. [RK3568 パワーとIOドメイン: RK809-5、離散レールとスタンバイ](/ja/articles/rk3568-power-io-domain-hardware/)
3. [RK3568 DDR設計:デバイス、トポロジー、ECCおよびルーティング制約](/ja/articles/rk3568-ddr-topology-routing/)
4. [RK3568 ブートストレージ: eMMC、FSPI、NAND、SDMMC回路](/ja/articles/rk3568-storage-emmc-fspi-sdmmc-hardware/)
5. [RK3568 高速拡張:USB、SATA、PCIeのマッシングとクロック](/ja/articles/rk3568-usb-sata-pcie-hardware/)
6. [RK3568 イーサネット ハードウェア:デュアル GMAC、RGMIIおよびQSGMII](/ja/articles/rk3568-ethernet-rgmii-qsgmii-hardware/)
7. [RK3568 ディスプレイとカメラ: VOP、MIPI、HDMI、パワー](/ja/articles/rk3568-display-camera-hardware/)
8. [RK3568 音声と制御:I2S、UART、SPI、CAN、I2C](/ja/articles/rk3568-audio-control-interfaces-hardware/)
9. [RK3568 PCBの設計: スタッキング、エスケープルーティングとリターンパス](/ja/articles/rk3568-pcb-stackup-return-path-design/)
10. [RK3568 の量産前レビュー：熱設計、ESD、実装、保管](/ja/articles/rk3568-thermal-esd-assembly-hardware/)

## 本シリーズのスコープと使用 {#scope-and-use-of-this-series}

パワー、メモリ、ストレージ、高速IO、ネットワーキング、マルチメディア、制御、PCBおよび生産を通じて最小システムから読みます。 二つのPDFは言語版に一致していません。その異なるスコープが特定されます。 オリジナルのピンマップ、トポロジーテーブル、デバイスリストの交換ではなく、エンジニアリングトップの再編成です。 実装前に、元のTRM、errata、実際のSDKを確認してください。

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
