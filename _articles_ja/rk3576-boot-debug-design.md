---
title: RK3576ブートとデバッグデザイン:ストラップ、マスクローム、UART、JTAG
description: 信頼できる回復道は生産の設計の部分です。 ブート抵抗器を定義し、起動障害後にワイヤを追加するのではなく、回路図内のUARTとUSBダウンロードアクセスをデバッグします。
excerpt: 信頼できる回復道は生産の設計の部分です。 ブート抵抗器を定義し、起動障害後にワイヤを追加するのではなく、回路図内のUARTとUSBダウンロードアクセスをデバッグします。
translation_key: rk3576-boot-debug-design
slug: rk3576-boot-debug-design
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
image: /assets/rk3576-hardware-series/rk3576-en-p28.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

<!-- rk3576-hardware-v11-deep-20261109 -->

# RK3576ブートとデバッグデザイン:ストラップ、マスクローム、UART、JTAG

信頼できる回復道は生産の設計の部分です。 ブート抵抗器を定義し、起動障害後にワイヤを追加するのではなく、回路図内のUARTとUSBダウンロードアクセスをデバッグします。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.1.3–2.1.6

## ブートの選択および2つの回復モード {#boot-selection-and-two-recovery-modes}

SARADC_IN0_BOOT (ピンA25) は、ブートオーダーを選択します。 ソースの図は、Config1–11 をリストします。 デフォルト eMMC は Config10/11 および UFS は Config7/8 を使用します。 Config1は、eMMCクロック/データを短くすることなく、この入力をSomasromに整えています。 SARADC_IN1のinvokes回復を、別のメカニズム囲んで下さい。 関係のないアナログセンシングのために再利用するのではなく、BOOT関数を予約します。 オリジナルのフィギュアを使用して、完全な抵抗の組み合わせ。

## PCIe SSD ブートは、ネイティブブートROM ブートではありません {#pcie-ssd-boot-is-not-native-bootrom-boot}

ガイドはネイティブPCIe BootROMブートをサポートしていません。 FSPI の SPI フラッシュのコードは、最初に PCIe を初期化し、SSD システムを読み込む必要があります。 SPI フラッシュ、回復、画像のメンテナンスを一緒に計画します。 NVMe ソケットだけでは完全なブート設計ではありません。

## デバッグピンと生産アクセス {#debug-pins-and-production-access}

パワーアップの前にSDMMC0_DETN(ピン1U21)を安定させるホールド:JTAGへの高いデフォルト、SDMMC0に低;ガイドには1nFが含まれています。 起動後に制御します。 2線式SWDはTCK/TMS、M0はVCCIO1のSDMMC0およびM1はPMUIO1のUART0_M0を共有します。 UART0 は 1500000bps にデフォルトで設定します。 100Ωシリーズ抵抗、ESD保護、アクセス可能な試験ポイントを保持します。 画像をバウドレートを変更することがあります。 5V UARTアダプタを直接使用しないでください。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| マスクローム | SARADC_IN0_BOOT = GND の | Config1; 回復とは異なる |
| UART電圧ドメイン | PMUIO1 | 実際の供給を一致して下さい |
| 試験ポイント | ≥0.7mm / 2.54mm | テストパッドの直径/任意ヘッダー ピッチ |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・2-6](/assets/rk3576-hardware-series/rk3576-en-p28.webp)](/assets/rk3576-hardware-series/rk3576-en-p28.webp)

オリジナル・PDF 28・2-6

## ArmSoM製品開発パス {#armsom-products-and-development-path}

CM5は、カスタムキャリアに統合コンピューティングをもたらします。 Sige5は、初期のLinuxと周辺評価をサポートしています。 SoCインターフェース機能では製品が露出するわけではありません。 購入やレイアウト前にコネクタ、ボードリビジョン、システムイメージをチェックします。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## シリーズ読書注文 {#series-reading-order}

- [RK3576 ハードウェア設計シリーズ:最小システムから DDR および USB](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 最小システム: 回路図のレビューから再現可能な最初のブートまで](/ja/articles/rk3576-hardware-bringup/)
- [RK3576時計設計:24MHzクリスタル、32kHzスタンバイと周辺クロック](/ja/articles/rk3576-clock-circuit-design/)
- [RK3576 リセット設計: NPOR、RK806S-5、ウォッチドッグおよびサーマルシャットダウン](/ja/articles/rk3576-reset-watchdog-design/)
- [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
- [RK3576 USB および Type-C ハードウェア補足: 多重化、回復、保護](/ja/articles/168-rockchip-rk3576-usb/)
