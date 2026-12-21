---
title: RK3568の可聴周波および制御:I2S、UART、SPI、CANおよびI2C
description: 'RK3568 オーディオと制御: I2S、UART、SPI、CAN、I2C — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。'
translation_key: rk3568-audio-control-interfaces-hardware
slug: rk3568-audio-control-interfaces-hardware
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
image: /assets/rk3568-hardware-series/rk3568-cn-p113.webp
excerpt: 'RK3568 オーディオと制御: I2S、UART、SPI、CAN、I2C — ソースベースの回路、インターフェイスの制約、PCBおよび検証境界。'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

# RK3568の可聴周波および制御:I2S、UART、SPI、CANおよびI2C

本シリーズでは、RK3568 Hardware Design Guide V1.1（中国語、2021-06-08）と、別冊の High Speed PCB Design Guide V1.0.0（英語、2021-04-12）を、設計時の疑問に沿って整理します。ArmSoM [Sige3](https://www.armsom.org/sige3) は RK3568B2 を搭載しています。[ボードの資料](https://docs.armsom.org/armsom-sige3)は、各設計テーマを学び評価する際の製品側の参考になります。SoC のリファレンス回路は、Sige3 の全回路や利用可能な全インターフェースを示すものではありません。SDK/BSP、カーネル、シリコンのリビジョン、ファームウェア、周辺機器の組み合わせを確認してください。数値は原資料に基づく参考値であり、ArmSoM によるハードウェア実測値ではありません。

CN V1.1 §2.3.11; §2.3.13–2.3.17 · PDF 111–125,132–137**

## 内部音声は外部ピングループではありません {#internal-audio-is-not-an-external-pin-group}

I2S コントローラーは 4 つの I2S0 の 1 つ内部に HDMI2.0 TX に接続し、外部 IO に muxed ではないです。 I2S1は8 TX + 8 RXをI2S/PCM/TDMと提供します;I2S2およびI2S3はそれぞれ2 TX + I2S/PCMが付いている2 RXを提供します。 ソースは16-32ビット、192kHzおよびマスター/スレーブ操作までリストしますが、1つのコントローラーのプロトコルモードは相互に排他的です。 コルセックの役割、MCLK/BCLK/LRCK、アナログ供給およびIOレベルを一緒に決定して下さい。

## 全体としてmuxグループを選択します {#select-mux-groups-as-a-whole}

UART、SPI、CAN の M0/M1/M2 は独立したポートではなく、1 つの機能の代替場所を記述します。TX_M0 は RX_M1 と対合できません。 ソースは10 UART、4つの一般的なSPI、3つのCAN、6 I2Cおよび16 PWMチャネルまでカウントします。 これらは、管理リソースであり、ボードがそれらを露出する保証ではありません。 GPIO は _u/_d/_z の平均リセットプルアップ/プルダウン/ハイインピーダンス; レビューリセットと周辺起動状態。

## I2C、SPIおよび基板対基板配線 {#i2c-spi-and-board-to-board-wiring}

デフォルトでは、PMIC の I2C0 が予約されます。 推奨SCL/SDAプルアップは2.2kΩで、バスのロードと正しいIOレールに縛られたため調整されます。 アドレスの競合を避ける。HDMI DDCは専用です。 一般SPIは参照22Ωのクロック抵抗器を使用し、4/8/16ビット、マスター/スレーブおよびフル/ハーフの複式アパートを支えます。 ボード・ツー・ボード・リンクでシリーズ抵抗、TVS、接地およびケーブルを検証して下さい; ベア・ソックIOは分野レベルの産業インターフェイスではないです。

## CAN-rate のワーディングを解決 {#resolve-the-can-rate-wording}

134ページでは、プロトコルモードやレートフェーズを明確に分離することなく、1Mbpsと8MbpsとCAN 2.0Bをリストしています。 8Mbps で古典的な CAN を確立したり、CAN FD を検証したりしません。 TRM、コントローラードライバー、トランシーバー、バス構成を確認してください。 PWMの赤外線受信のために、選択したIOドメインが電源を入れたままであることを確認し、待機中のシステムを目覚めることができます。

## ソースパラメータと制約 {#source-parameters-and-constraints}

| アイテム | ソース参照 |
| --- | --- |
| I2S0 | 内部HDMI |
| I2S1 | 8 TX + 8 RXの |
| I2S2 / I2S3 | 2 TX + 2 RX 各 |
| I2C | ≤400Kbit/sec;7ビット/10ビット |
| SPI | 4/8/16ビット、CLK 22Ω |

## ソース図 {#source-figures}

ソースページスクリーンショットは、回路ラベルとコンテキストを保存します。 記事のテキストとパラメータテーブルは編集可能になります。 中国語ガイドの英語版は付属していませんので、その数字は中国語を4つの言語で残しています。 別々の英語PCBガイドからのイメージはそれに応じて分類されます。 ページの参照は、物理的なPDFページです。

[![RK3568 オーディオと制御: I2S、UART、SPI、CAN、I2C — 中国ハードウェアガイド、PDF 113](/assets/rk3568-hardware-series/rk3568-cn-p113.webp)](/assets/rk3568-hardware-series/rk3568-cn-p113.webp)

中国語のハードウェアガイド・PDF 113

[![RK3568 オーディオと制御: I2S、UART、SPI、CAN、I2C — 中国ハードウェアガイド、PDF 135](/assets/localized/figures/en/164ddfe070305ef1e7cb.webp)](/assets/localized/figures/en/164ddfe070305ef1e7cb.webp)

中国語のハードウェアガイド・PDF 135

## さらなる読書と開発リソース {#further-reading-and-development-resources}

- [RK3568のハードウェア設計:10回路、PCBおよび生産のトピック](/ja/articles/rk3568-hardware-design-series/)
- [RK3568 ディスプレイとカメラ: VOP、MIPI、HDMI、パワー](/ja/articles/rk3568-display-camera-hardware/)
- [RK3568 PCBの設計: スタッキング、エスケープルーティングとリターンパス](/ja/articles/rk3568-pcb-stackup-return-path-design/)
- [ArmSoM Docs](https://docs.armsom.org/)
- [ArmSoM](https://www.armsom.org/)
