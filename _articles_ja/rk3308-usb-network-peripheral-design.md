---
title: RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ
description: RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
excerpt: 実際のボードのリビジョンの回路制約、ソースパラメータ、検証。
translation_key: rk3308-usb-network-peripheral-design
slug: rk3308-usb-network-peripheral-design
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- P2pro
tags:
- RK3308
- ハードウェア設計
- ArmSoM
image: /assets/localized/figures/en/3d9001ca97cd457f6636.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ

RK3308ハードウェア設計ガイドV1.0(2018-09-14)に基づいて、2023 V1.1の互換性ノートを使用して、バリアント境界を特定します。 P2 Pro は RK3308B-S を使用します。歴史的な参照は、ボードのデザインを置き換えません。 このページの翻訳は、ページごとの完全ではありません。 ソース値はArmSoM測定ではありません。 実際のインターフェース、SDK/BSP、カーネル、ファームウェアを基板のリビジョンにチェックします。

**RK3308硬件设计指南_V1.0_20180914.pdf** · §2.4; 互換性V1.1 §7

## USB設計の前にサフィックスをチェック {#check-the-suffix-before-usb-design}

RK3308では、USB0はOTG/flashingとUSB1がホストされています。 参照はIDのDP/DMおよび100Ωで2.2Ωを使用します。 2018 USB_RBIAS の要件は、133Ω1% が古いシリコンに属しています。2023 ノートマークは、SMIC S の NC として C15 で、対応する GF 外部抵抗器配置を変更します。 P2 Pro は B-S を使用します。古い描画から抵抗を追加するのではなく、コンポーネントの人口を判断する前に、実際の回路図を調べます。

## ネットワークをシステムとして見直し {#review-networking-as-a-system}

100Mbps RMIIは外部PHYを必要とします。 クロックは水晶やMAC_CLKから来るかもしれません。選択した参照から方向を定義します。 PHY リセットが RC 回路を使用する場合、ガイドは制御可能な PHY 電力を必要とします。 MDIOは、プルアップを必要としています。 SDIO 3.0 Wi-Fi/BTは、SoC SDIO/UARTレベル、CTS/RTS方向とPCMパスに一致しなければなりません。 ソーステーブル2-20はRMIIデータMAC_TXD[2:0]/RXD[2:0]をラベル付けします。 これを未解決に扱い、第三のRMIIのデータ ワイヤーを発明するのではなく、PinOut/TRMに相談して下さい。

## ディスプレイとサービスアクセスコヒーレントをキープ {#keep-display-and-service-access-coherent}

LCDC は 18 のデータ信号を露出します。 ソース図から RGB/MCU のマッピングを選択します。 MCU-panel RD、WR、CS、CMD は、任意の GPIO 置換ではなく、その定義された機能マッピングを必要とします。 UART2_M0 を SDMMC が UART2_M1 と競合したときに予約します。 外部コネクタは、シリーズ保護、ESDリターンパス、非動力のチェックも必要です。 独立したインターフェイスの成功はシステム安定性を証明しないので、持続的なネットワークの交通、USBの熱プラグ、表示更新および可聴周波を、確認して下さい。

## ソース図とレビューページ {#source-figures-and-review-pages}

中国語のみのオリジナルは、このバッチでご利用いただけます。 同じソースイメージを4言語で使用し、図文を保持する。画像ラベルは翻訳されていない。 編集可能。 ページの数字は、物理的なPDFページです。

[![RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ・PDF 43](/assets/localized/figures/en/3d9001ca97cd457f6636.webp)](/assets/localized/figures/en/3d9001ca97cd457f6636.webp)

PDF 43 データシート

[![RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ・PDF 45](/assets/localized/figures/en/37f94e9feee9320af30c.webp)](/assets/localized/figures/en/37f94e9feee9320af30c.webp)

PDF 45 データシート

[![RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ・PDF 47](/assets/localized/figures/en/3b50987428b350a07072.webp)](/assets/localized/figures/en/3b50987428b350a07072.webp)

PDF 74 データシート

[![RK3308周辺機器:USB、RMII、ディスプレイ、デバッグ・PDF 48](/assets/localized/figures/en/6e33410ee69b68584a4a.webp)](/assets/localized/figures/en/6e33410ee69b68584a4a.webp)

PDF 48 データシート

## ArmSoM製品とドキュメント {#armsom-products-and-documentation}

- [ArmSoM P2 Pro](https://www.armsom.org/product-page/p2pro)・[P2 Pro Docs](https://docs.armsom.org/armsom-p2pro)

## 続きを読みます {#continue-reading}

- [シリーズ内容](/ja/articles/rk3308-hardware-design-series/)
- [RK3308 起動とストレージ:クロック、FLASH_SEL と回復](/ja/articles/rk3308-clock-boot-storage-design/)
- [RK3308 パワーと DDR: レール、スタンバイ、S バリアント](/ja/articles/rk3308-power-ddr-hardware-design/)
- [RK3308 マイク配列:アナログ、I2S、PDM、ループバック](/ja/articles/rk3308-audio-array-hardware-design/)
- [RK3308 熱、ESDおよび生産レビュー](/ja/articles/rk3308-thermal-esd-production-design/)
