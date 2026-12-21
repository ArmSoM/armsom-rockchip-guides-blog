---
title: RK3528アーキテクチャ:メモリ、4Kビデオと共有PHY
description: RK3528 V1.0 CPU、DDR、コーデックおよびSige1プロジェクトのための板レベルの限界のインターフェイス指定。
excerpt: RK3528 V1.0 CPU、DDR、コーデックおよびSige1プロジェクトのための板レベルの限界のインターフェイス指定。
translation_key: rk3528-architecture-memory-media
slug: rk3528-architecture-memory-media
lang: ja
date: '2026-11-10'
author: ArmSoM 編集部
category: production
products:
- Sige1
tags:
- RK3528
- データシート
- ハードウェア設計
- ArmSoM
image: /assets/datasheet-series-20261110/rk3528-datasheet-p14.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

この記事では、指定されたデータシートのリビジョンを使用します。 値は、ArmSoM測定ではなく、ベンダー仕様です。新しいハードウェア検証は行いません。 実際のシリコンリビジョン、基板スキーマティック、SDK/BSP、カーネル、ドライバを確認します。 説明と編集可能なテーブルは、読み出しを手助けします。 完全な仕様とビット定義については、元のPDFを参照してください。

RK3528・RockchipRK3528データシート V1.0-20230522.pdf・PDF 6–14.**


[![RK3528アーキテクチャ:メモリ、4Kビデオと共有PHY](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)](/assets/datasheet-series-20261110/rk3528-datasheet-p14.webp)

※オリジナル英語図、ソースPDF p 日 時


## コンピューティングとブートリソース {#compute-and-boot-resources}

RK3528は、メディア処理と接続をターゲットにしています。 このリビジョンは、専用のNPUをリストしません。別のチップのAI仕様は、転送できません。

| アイテム | 仕様/ソースノート |
|---|---|
| CPU | 4×Cortex-A53・Armv8-A・ネオン/FPU・TrustZone |
| GPU | Mali-450・OpenGL ES 1.1/2.0・OpenVG 1.1 |
| SRAM | 64 KB + PMU(プム) 8 KB |
| MCU | 皮質M0 · 8 KB TCM |
| ブート | SPI/eMMC/SDMMC;USBのダウンロード |
| クロック | 24 MHz リファレンス・5 PLL |
| 電圧ドメイン | ARM / GPU / LOGIC / PMU |
| DMA | 3 DMAC; 8 チャネル/32 要求/各 2 割込み出力 |
| セキュリティー | SHA-1/224/256、MD5、SM3、HMAC、AES-128/192/256、DES/TDES、SM4;PKA ≤4096ビット;16 DDR地域 |



## メモリとストレージ {#memory-and-storage}

32ビットインターフェイスと4 GBの天井は、すべてのSige1の装着メモリではなく、コントローラーを記述します。 DDRタイプは、代替設計です。 ブートのサポート、バス電圧およびファームウェアは、ボードに一致しなければなりません。

| アイテム | 仕様/ソースノート |
|---|---|
| DDR | 32ビット・≦4 GB・DDR3/DDR3L/LPDDR3/DDR4/LPDDR4/LPDDR4X |
| eMMC | 5.1・HS400・コマンドキュー・1/4/8ビット |
| SDMMC | SD 3.0 / MMC 4.51・4ビット |
| FSPI | 1/2/4ビット |



## ビデオ、グラフィックおよび表示 {#video-graphics-and-display}

別の限界、符号化し、表示は分けられます。 コーデック、ビット深さ、フレームレート、帯域幅、および出力を一緒にチェックします。 4Kデコードは、すべての同時の組み合わせを証明しません。

| アイテム | 仕様/ソースノート |
|---|---|
| 4Kデコード | H.264 BP/MP/HP L5.1 + MVC;H.265 Main/Main10 L5.1 ハイチラー;AVS2・4K×2K @60 |
| その他のデコード | MPEG-1/2/4、AVS/AVS+、VC-1・1080p60;H.263・576p60 |
| ビデオエンコーディング | H.264 HP L4.2/H.265 主要な L4.1 高い層 · 1080p60 |
| JPEG | 48×48–8176×8176 · 76 ピクセル/秒 · ROI · 400/420/422/440/411/444 |
| 2D | 入力 ≤8192×8192;出力≤4096×4096;0/90/180/270°のミラー、アルファを回して下さい |
| VDPP | YUV420/422入力;YUV444出力もリスト;デインターレース幅≤1920;DMSR/ZME |
| HDMI | 2.0b・4K 10bit @60・HDR10 / HLG / HDR Vivid |
| CVBS | 480i / 576i |
| ディスプレイレイヤー | 1クラスター+ 4つのスマートな層 |



## 共有 PHYs と制御インタフェース {#shared-phys-and-control-interfaces}

ソースはUSB 2.0のホスト+ USB 2.0 OTG + PCIe、かUSB 2.0のホスト+ USB 3.を与えます これらの選択肢にUSB 3とPCIeを追加しないでください。 PCIeセクションでは2.1と基本仕様3.0の両方が言及していますが、明示的な料金は2.5 / 5.0 Gbit / s、1レーン、RCモードです。 Gen3の速度は確立されていません。

| アイテム | 仕様/ソースノート |
|---|---|
| イーサネット | 1×10/100/1000 MAC (RGMII/RMII) + 1×10/100 MAC/PHY |
| PCIe | x1 RC・2.5/5.0 Gbit/s |
| UART | 8 · ≤4 Mbit/s |
| I2C | 8・100/400 kbit/s・7/10ビットアドレス |
| SPI | 2 |
| PWM | 8×32ビット、IR:PWM3/PWM7 |
| SARADC | 10ビット・4つの単一味方された入力・≤1 MS/s |
| TS | 2入力;2 PTI、各96 PID/32 PES-ES/16 PCR/96セクション フィルター;1 PVR |
| ISO7816 | T0 / T1 |



## オーディオルーティングとソースの問題 {#audio-routing-and-source-issues}

SAI0/1 は GPIO を使用します、SAI2 は内部のコーデックの送信道であり、SAI3 は HDMI の送信道です; 4 つのブロックは 4 つの外的な港ではないです。 マッチング機能の細部なしで図にCAN×4が現れます。 HDMI テキストの 10.2bps ユニットは不備です。 温度の分解能は、セクション間でも異なります。電気記事を参照してください。 これらは、未確認の仕様に無事に変換されません。

| アイテム | 仕様/ソースノート |
|---|---|
| SAI0/2 | 2つのチャネル;SAI2 TXだけ |
| SAI1/3 | 8つのチャネル;SAI3 TXだけ |
| SAI | 16～32ビット・≦192 kHz |
| PDM | 8チャンネル・16～24ビット・≦192 kHz |
| SPDIF | HDMI / GPIO |
| DAC | 24ビット・8/12/16/24/32/44.1/48/96 kHz |



## ArmSoM製品とアプリケーション制限 {#armsom-products-and-application-limits}

Sige1はRK3528プロダクト記入項目ポイントです。 チップ機能とは、すべてのインターフェイスがボードに露出されていることを意味しません。Sige1 のドキュメントは、コネクタ、電圧、画像、ピンの割り当てに使用されます。

- [Sige1](https://www.armsom.org/sige1)・[Docs](https://docs.armsom.org/armsom-sige1)

## データシートシリーズとオリジナルPDF {#datasheet-series-and-original-pdf}

- [RK3528の概要](/ja/articles/rk3528-datasheet-v10/)
- [RK3528アーキテクチャ:メモリ、4Kビデオと共有PHY](/ja/articles/rk3528-architecture-memory-media/)
- [RK3528 パッケージとピン: 401 ボールの割り当て](/ja/articles/rk3528-package-pin-reference/)
- [RK3528電気・熱ガイド:供給、I/Oおよび熱抵抗](/ja/articles/rk3528-electrical-power-thermal/)
- [PDFファイルのダウンロード](/assets/datasheet-series-20261110/Rockchip-RK3528-Datasheet-V1.0-20230522.pdf)
