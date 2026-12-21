---
title: RK3572の最低システム:24 MHzの時計、調整、ブートおよびUARTの持ち上がり
description: RK3572 は、水晶、リセット、ADC、Somasrom、UART0 および JTAG をカバーする、シーケンスを巻き込みます。
excerpt: RK3572 は、水晶、リセット、ADC、Somasrom、UART0 および JTAG をカバーする、シーケンスを巻き込みます。
translation_key: rk3572-minimum-system-bringup
slug: rk3572-minimum-system-bringup
lang: ja
author: ArmSoM 編集部
category: production
products: []
tags:
- RK3572
- ハードウェア設計
- ArmSoM
date: '2026-11-19'
last_modified_at: '2026-12-01'
image: /assets/rk3572-hardware-20261119/guide-en-2-1.webp
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

## 利用条件 {#applicability}

このガイドでは、ArmSoM Zero5プロジェクトでRK3572ボードの設計と評価をサポートしています。 RK3572ハードウェア設計ガイドV1.1と付属のハードウェアパッケージを使用しています。 SoC インターフェイスは必ずしもボードに露出されていない。 最終的な Zero5 構成、オペレーティングシステム、カーネルのバージョンは、特定のハードウェアリビジョンのドキュメントに対してチェックする必要があります。 本記事ではArmSoMハードウェア測定が行なわれず、

RK3572 が最初にボードが UART の出力、チェック力、メインクロック、リセット、ブートセレクションを生成しなければ DDR やシステムイメージを非難します。 UART0、USB DRD0 および強制的な Maskrom のアクセスを一緒に保存して下さい従って不慮のブートの貯蔵とデバッグは可能まま。

## 1. . 24 MHzの時計および負荷コンデンサー {#1-the-24-mhz-clock-and-load-capacitors}

[![24 MHzの水晶参照回路](/assets/rk3572-hardware-20261119/guide-en-2-1.webp)](/assets/rk3572-hardware-20261119/guide-en-2-1.webp)

*24 MHzの水晶参照回路*

| チェック | 設計要件 |
|---|---|
| クリスタル | 24 MHz;CL ≤12 pF;±20 ppm |
| XOUT | 22 Ω |
| フィードバック抵抗器 | 510 kΩ |
| 参照の負荷コンデンサー | 18 pF;水晶CLおよび寄生虫のために、できればC0G/NP0を調節して下さい |

18 pFは参照の価値、すべての24 MHzの水晶のための普遍的な選択ではないです。 4パッドのクリスタルの地上パッドを地面にし、SOCに近い結晶とコンデンサを保ちます。 測定時のプローブキャパシタンスのアカウント;プローブ誘発オシレータの故障は、欠陥のあるSoCの証拠ではありません。

## 2. . 32.768 kHz、クロック出力とスタンバイ {#2-32768-khz-clock-outputs-and-standby}

外的なRTCの時計の指定は32.768 kHz、±30 ppmおよび45%-55%の義務周期で、その供給までのPMUIO0の供給から0.7回からの高レベルです。 CLK32K_IN IOMUX の設定と、内部プルダウンがオープンドレーンソースの無効になっていることを確認します。 内部のPMU_PVTMか保持力構成とともに外的な低頻度スタンバイのクロックを選んで下さい。

| 出力 | ガイドにリストされている頻度 |
|---|---|
| REF_CLK0 / REF_CLK1 / REF_CLK2 | 10, 12, 20, 24, 25, 26, 27, 37.125, 40, 50, 58.5, 74.25, 100 MHz |
| ETH0_CLK25M / ETH1_CLK25M | 25 MHz |
| CAM_CLK0 / CAM_CLK1 / CAM_CLK2 | 24 MHz; 27 / 37.125 / 74.25 MHz |
| CLK0_32K_OUT / CLK1_32K_OUT | 24 MHzの発振器によって決まって下さい;それが無効にされたとき停止して下さい |

## 3. . 脈拍幅および力の沈殿の遅れを調節して下さい異なる {#3-reset-pulse-width-and-power-settling-delay-differ}

[![RK3572のリセット回路](/assets/rk3572-hardware-20261119/guide-en-2-3.webp)](/assets/rk3572-hardware-20261119/guide-en-2-3.webp)

*RK3572のリセット回路*

NPOR_uはP32にあり、活動的な低いです。 ガイドは、24 MHzクロックの100サイクルを、4 µsとほぼ同等に記述しています。 余白の周期が4.17 µsについての100周期はあります;余白が付いている周期の条件への設計。 最終供給が解決した後、少なくとも1 msのリセットを保持します。参照範囲は5-200 msです。 これらは異なるタイミングの要件です。

RESET_LをPMUIO0_VCC1V8まで引きて下さい;参照の不足分コンデンサーは100 nFです。 PMICの双方向RESETBでコンセプションを回避するために、オープンドレイン外部のwatchdog出力を優先します。 サーマルプロテクションは、TSADC、RST_OUT、リセットチェーンを介して動作することができます。通常のデバッグGPIOとしてこのパスを再特定しないでください。

[![リセットと熱保護パス](/assets/rk3572-hardware-20261119/guide-en-2-4.webp)](/assets/rk3572-hardware-20261119/guide-en-2-4.webp)

*リセットと熱保護パス*

## 4. . ブート ADCの選択および回復アクセス {#4-boot-adc-selection-and-recovery-access}

SARADC_IN0_BOOTはブートの順序を選びます;それを引っ張ることはUSBのmmomasromを書き入れます。 SARADC_IN1の回復ボタンは、代わりに回復を提供します。 SoC付近の1%ディバイダー抵抗器を使用してください。 次のブート選択テーブルは、DDRBIN ADC Configテーブルと混同しないでください。

| 設定 | ラインナップ | ダウン | ADC | ブートの順序 |
|---|---|---|---|---|
| 1 | NC | 10 kΩ | 0 | USB(Maskrom) |
| 2 | 10 kΩ | 1.13 kΩ | 416 | FSPI0 → USB の |
| 3 | 10 kΩ | 2.49 kΩ | 816 | FSPI1_M0 → EMMC → USB |
| 4 | 10 kΩ | 4.3 kΩ | 1231 | FSPI1_M1 → EMMC → USB |
| 5 | 10 kΩ | 6.8 kΩ | 1658 | FSPI0 → UFS → USB |
| 6 | 10 kΩ | 10 kΩ | 2048 | FSPI1_M0 → UFS → USB |
| 7 | 10 kΩ | 14.7 kΩ | 2437 | UFS → USB の |
| 8 | 10 kΩ | 23.2 kΩ | 2862 | UFS → SDMMC0_m0 → USB |
| 9 | 10 kΩ | 40.2 kΩ | 3279 | EMMC → SDMMC0_m1 → USB |
| 10 | 10 kΩ | 88.7 kΩ | 3680 | EMMC → SDMMC0_m0 → USB |
| 11 | 10 kΩ | NC | 4095 | EMMC → USB |

[![ブート ADC抵抗器構成](/assets/rk3572-hardware-20261119/guide-en-2-5.webp)](/assets/rk3572-hardware-20261119/guide-en-2-5.webp)

*ブート ADC抵抗器構成*

bootROM は PCIe SSD から直接起動しません。 SSDシステムディスクは、SPI Flashなどのサポートストレージから起動ローダーを必要とするため、PCIeの初期化が続きます。 SSD ホスト OS は PCIe BootROM サポートを確立しません。

## 5. .. UART、JTAG、ファーストボードチェック {#5-uart-jtag-and-first-board-checks}

デフォルトデバッグポートは、1500000 バドのUART0 M0です。 JTAG M0 は SDMMC0 ピンをシェアしています。 SDMMC0_DETN_M0 (T33) はブート時にサンプル化され、内部プルアップと参照 1 nF コンデンサー: デフォルトで JTAG を選択、SD を低選択; IOMUX は後続的に引き継ぎます。 JTAG M1はUART0 M0をシェア: U33はTX/TCKとV32はRX/TMSです。 100Ωシリーズ抵抗器とTVSの位置を準備し、2.54 mmヘッダーまたはテストパッドを少なくとも 0.7 mm の直径で使用し、I/O 供給電圧に一致させます。

短絡チェック、シーケンシング、24 MHz、RESET_Lリリース、マスクローム列挙、DDR初期化、ブートストレージ、カーネルログを順番に実行します。 各ステージでスコープトレース、UARTログ、ファームウェアバージョンを保存します。 電源、メモリの訓練およびソフトウェアの欠陥を区別するために一度に1つの構成を変えて下さい。

## ArmSoM製品と次の手順 {#armsom-products-and-next-steps}

コンパクトなRK3572製品では、ArmSoMのゼロフォームファクタプランから始めて、ディスプレイ、ストレージ、ネットワーク、パワーインターフェイスをリストして設計ニーズを把握できます。 計画記事は、リリースされたモデル仕様や最終回路図ではありません。 利用可能なプラットフォームを選択してインターフェイスをチェックするときに、公式の製品カタログとドキュメントを使用します。

- [RK3572/ArmSoM Zero製品プラン](/ja/articles/rockchip-rk3572-armsom-zero-preview/)
- [ArmSoM](https://www.armsom.org/category/all-products)・[ArmSoM Docs](https://docs.armsom.org/)

## このシリーズを通した読解パス {#reading-path-through-this-series}

- [RK3572データシート V1.1:仕様、インターフェイス、リビジョン変更](/ja/articles/rk3572-datasheet-v10/)
- [RK3572 ハードウェア設計:リファレンス選択からファーストボード検証まで](/ja/articles/rk3572-hardware-design-series/)
- [RK3572 最小システム:24 MHz クロック, リセット, ブートとUART 立ち上げ](/ja/articles/rk3572-minimum-system-bringup/)
- [RK3572 パワーデザイン:ドメイン、RK806-5、デュアルPMICオプション](/ja/articles/rk3572-power-domains-pmic/)
- [RK3572 DDRの設計:LPDDR4XおよびLPDDR5回路およびPCBの制約](/ja/articles/rk3572-ddr-circuit-pcb/)
- [RK3572 DDRBIN 構成: テンプレート、ADC 選択と複数のプロファイル](/ja/articles/rk3572-ddrbin-adc-configuration/)
- [RK3572 ストレージとブート: eMMC、UFS および FSPI 配線と電源](/ja/articles/rk3572-storage-boot-design/)
- [RK3572 USBとType-C:プログラミング、ロール、パワー検出](/ja/articles/rk3572-usb-typec-power-design/)
- [RK3572 PCIeとSATA:コンボPHYマルチプレックス、クロック、ルーティング](/ja/articles/rk3572-high-speed-interface-design/)
- [RK3572 ディスプレイとカメラ: HDMI、eDP、MIPI、電圧マッチング](/ja/articles/rk3572-display-camera-design/)
