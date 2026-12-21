---
title: 'RK3576制御インタフェース: UART、I2C/I3C、SPI、CANおよびPWM'
description: 'RK3576制御インタフェース: UART、I2C/I3C、SPI、CAN、PWM。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
excerpt: 'RK3576制御インタフェース: UART、I2C/I3C、SPI、CAN、PWM。 回路、PCBのルーティングと検証チェック、CM5およびSige5開発リンク付き。'
translation_key: rk3576-industrial-control-interfaces
slug: rk3576-industrial-control-interfaces
lang: ja
date: '2026-11-09'
author: ArmSoM 編集部
category: production
products:
- CM5
- Sige5
tags:
- RK3576
- ハードウェア設計
- CM5
- Sige5
image: /assets/rk3576-hardware-series-2/rk3576-en-p160.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-rest-20261109 -->

# RK3576制御インタフェース: UART、I2C/I3C、SPI、CANおよびPWM

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.13–2.3.18

## ポートをカウントする前に、mux と物理レイヤーをチェック {#check-mux-and-physical-layers-before-counting-ports}

ガイドは12 UART、5つの一般的なSPIコントローラー、2つのCAN FDおよび2つのI3Cのコントローラーをリストします。 UART0_M0はデフォルトのデバッグポートです。 UART0はフロー制御がなく、他のRTS / CTSの可用性はmuxに依存しています。 UARTはRS232/RS485電気インターフェイスではなく、CAN TX/RXはCAN_H/CAN_Lではありません。 適切な外部トランシーバーおよび電圧レベルを使用して下さい。

## I3CとI2Cは、異なるプルアップアレンジを使用します {#i3c-and-i2c-use-different-pull-up-arrangements}

混合I3Cは固定柵に盲目ではなくSDA_PUに引っ張られたSDAとSCL、SDAおよびSDA_PUを使用します。 I2C専用操作で普通の2線式プルアップを採用。 参照2.2kΩ I2C値はまだバスキャパシタンスに対する上昇時間チェックを必要とします。 I2C1はPMICを扱い、気につけない。 SPI クロック、データ、および選択は、一貫した mux グループを使用する必要があります。

## 制御出力は、起動と睡眠を通して動作しなければなりません {#control-outputs-must-work-through-boot-and-sleep}

CAN TX は、参照外面 4.7kΩ プルアップを使用します。 16 PWMチャンネルはありますが、LOGIC電源オフの赤外線ウェイクはPWM0_CH0/1に限られます。 デフォルト出力、後出力を非電力の周辺機器にチェックし、回復を待ちます。 産業用検証には、フィールドケーブル、トランシーバーの終了と保護が含まれます。 コントローラ操作だけでは、システム免疫検証ではありません。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | ソース参照 |
| --- | --- |
| UART / SPI | 12 / 5 |
| I3C | 2; 12.5Mbit/s |
| I2C 参照 | 400kbit/s; 2.2kΩ |
| CAN TX プルアップ | 4.7kΩ |
| PWM | 2 + 6 + 8 チャンネル |

## ソース図 {#source-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576 制御インタフェース: UART、I2C/I3C、SPI、CAN、PWM・ 2-155](/assets/rk3576-hardware-series-2/rk3576-en-p160.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p160.webp)

オリジナル・PDF 160・2-155

[![RK3576 制御インタフェース: UART、I2C/I3C、SPI、CAN、PWM・ 2-156](/assets/rk3576-hardware-series-2/rk3576-en-p168.webp)](/assets/rk3576-hardware-series-2/rk3576-en-p168.webp)

オリジナル・PDF 168・2-156

## ArmSoM開発パス {#armsom-development-path}

CM5は、カスタムキャリア上で繰り返されたコンピュートコア設計を削減します。Sige5は、ソフトウェアと周辺評価の開始点を提供します。 露出したインターフェイス、コネクタピン、電圧、およびSOC機能からそれらに干渉するのではなく、ボードのドキュメントでの画像サポートを確認します。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## 続きを読みます {#continue-reading}

- [RK3576 ハードウェア設計:30件](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 GPIO および SARADC: 電圧ドメイン、バックパワーおよびキー センシング](/ja/articles/rk3576-gpio-saradc-hardware/)
- [RK3576 FlexBus および DSMC: FPGA、PSRAM およびパラレル ルーティング](/ja/articles/rk3576-flexbus-dsmc-hardware/)
