---
title: RK182X SO-DIMMモジュール:アーキテクチャ、260ピンピンピン、パワーと統合
description: RK182X SO-DIMMモジュール:アーキテクチャ、260ピンピンピン、パワーと統合
excerpt: RK182X SO-DIMMモジュール:アーキテクチャ、260ピンピンピン、パワーと統合
translation_key: rk182x-sodimm-module-datasheet
slug: rk182x-sodimm-module-datasheet
lang: ja
date: '2026-11-02'
author: ArmSoM
category: ai
tags:
- RK182X
- RK1820
- RK1828
- RKNN3
- AI
image: /assets/rk182x/sodimm-block.webp
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

RK182Xは、推論と機械ビジョンのための**AIコプロセッサーです。 このガイドでは、ArmSoMホストまたはカスタムキャリア評価用の付属のRK182X SODIMMモジュールデータシートRev 1.1を使用しています。 スタンドアロン汎用ホストではなく、260ピンのSO-DIMM輪郭はAIM7、Jetson、メモリソケットとの交換性を確立しません。

[PDFファイル、PDFファイル24ページ](/assets/rk182x/RK182X-SODIMM-Datasheet-V1.1.pdf)

260ピンの信号リストと主要な電気限界を全て含むエンジニアリング読書ガイドです。 機能の詳細とインターフェーステスト条件をすべて元に相談してください。 ArmSoMの互換性やモデル性能測定は行いません。

## 1. . モデル、計算、メモリ {#1-models-compute-and-memory}

| モジュール | チップ | 内蔵DRAM | ソースモデル位置決め |
|---|---|---|---|
| RM1820SA0 | RK1820 | 2.5GB | 3B |
| RM1828SA0 | RK1828 | 5GB | 7B |

3つの独立した64ビットRISC-VのコアはSRV、VRV0およびVRV1です。 SRVはRV64GCBとベクトルコアRV64GCBVを実装しています。 それぞれにH/F/D FPU、32KBの命令のキャッシュ、32KBのデータ キャッシュおよび128KB L2があります。 VRV0/VRV1は128ビットベクトル単位を加えます。 一つのソースコードは、VR0 と言います。VRV0 は、ここにコンテキストから使われ、矛盾したレコードが使用されます。

NPUは、INT4/INT8/INT16/FP8/FP16/BF16を支えている**20 TOPS INT8**に評価されます。 TensorFlow、MXNet、PyTorch、カフェ、Tflite、Onnx NN、Android NN はソース全体にリストされています。 フレームワークをリストすることは、すべてのバージョン、演算子、モデルを保証するものではありません。

bootROMはFSPI/eMMC/SD/MMCのブートおよびUSB0/UART0/PCIe0のダウンロードを支えます。 512KBシステムSRAMとモジュールSPIフラッシュがあります。 組み合わせたSDMMCモードは排他的です:eMMC4.51は、CMDキューなしでHS200と1/4/8ビットバスをサポートしています。 SD3.0/MMC4.51は、1/4ビットをサポートしています。

## 2. . システムと画像処理ブロック {#2-system-and-image-processing-blocks}

クロックユニットは4つのPLLと24MHz入力、個別にgating、グローバル/ローカルソフトウェアリセットを持っています。 PMUドメインはVDD_TOP、VDD_LOGIC、VDD_PMUです。 64ビットのタイマーは3つの32ビットの watchdogと12個のインターコアのメールボックスがあります。 DMAには、メモリ/周辺機器、リンクリスト、マルチブロック転送機能を備えた、物理チャンネル、24チャンネルおよび22周辺リクエストグループが2つあります。

SRV と VRV の 64 用の入力番号 160 をインタールプトします。M/S モード ソフトウェアの中断、高レベルの感度およびプログラム可能な優先順位。 暗号エンジンは、AES-128/192/256、SM4、SHA-1、SHA-256/224、MD5、SM3、関連するHMAC、RSA最大4096ビット、ECC最大256ビット、SM2および多段式キーラダーをリストします。 プレゼンスは、すべてのレガシーアルゴリズムを採用する推奨事項ではありません。

JPEGエンコーディングは、Baseline/JFIF1.02 at16×16–65520×65520 で、デコードは48×48 で始まります。 デコダーの`RG888`ソースのスペルは、`RGB888`に静かに変更されるのではなく保持されます。

RGAはBT.601/709の転換、ダイザーリング、8192×8192の源/4096×4096の先の1/16–16のスケール、0/90/180/270程度の回転、XYのミラーリング、BitBLT、アルファ混合、YUV2YUV CSCおよびOSDの転用をリストします。 アップスケーリングは、bicubicのフィルタリングを使用しますが、ソースはsource>1992のバイリンガルに切り替えます。このスレッズ保持SDKの確認を保持します。 複数10ビット入力は to8-bit にクリップされますので、これはエンドツーエンド10ビット出力パイプラインの約束ではありません。

## 3. . インターフェイスと多重化 {#3-interfaces-and-multiplexing}

![USB/PCIe 多重化、ソース Fig.1-1](/assets/rk182x/sodimm-mux.webp)

2つのコンボPHYsは2つのPCIe2.1コントローラーおよび1つのUSB3.0 DRDのコントローラーに役立ちます;USBのSuperSpeedは1つのPHYに多重です。 各PCIeリンクは、方向ごとのx1、RC/EP、2.5/5.0Gbpsです。 条件のない同時ポートとして、すべてのUSB/PCIe関数をカウントしないでください。

| インターフェース | 源の機能 |
|---|---|
| イーサネット | 1つのMAC、RGMII、10/100/1000Mbps、完全な/半分の複式アパート、TSO/USO、IEEE1588-2002/2008 |
| USB2.0 DRD | 480/12/1.5Mbps, EHCI1.0, OHCI1.0a |
| USB3.0 DRD | 静的な装置か静的なxHCIのホスト |
| SPI | 2つのコントローラー、2つの破片は、構成可能なマスター/スレーブ選ばれます |
| I2C | 4人のマスター、7/10ビット アドレス、100k/400k/1Mビット/秒 |
| シンバス | スレーブ、バイト/ワード/32ビット/ブロック操作、PEC、アラート、UDID、クロックストレッチ |
| UART | 3、64 バイト TX/RX FIFO、5/6/7/8ビット、最大 4Mbps; UART2 フロー制御/ RS485 |
| PWM | 3つは、捕獲します、連続的な/一撃、二段のディバイダー、パワー キーの捕獲物、頻度メートル、カウンター |
| SAI | 1 つ、TX+4 RX、I2S/PCM/TDM、最大128 スロット、8-32 ビット スロット/有給の長さ |
| GPIO | レベル/上昇/落下/both 端の中断、極性、弱い引き、ドライブ強さ |
| OTP | 8Kビット、安全なアプリケーションのための6.5K;プログラム/読み取り/アイドル |

## 4. . 典型的なホスト接続 {#4-typical-host-connections}

![モジュールブロック図、図1.1-2](/assets/rk182x/sodimm-block.webp)
![PCIe接続、図1-3](/assets/rk182x/sodimm-pcie.webp)
![USB3.0 接続、図1-4](/assets/rk182x/sodimm-usb.webp)

PCIe は、ホスト RC, モジュール PCIe0 EP,12V/4A を、2.7kΩ ブート選択抵抗器で使用しています。 USB の例では、USB0 と 0Ω を選択します。 リセット、CLKREQ、WAKE/PERST、SMBus、デバッグUART/JTAG、ファンPWM/タコメータ、図と最終参照設計に対する見直し。 偽りだけでは、未確認のキャリアを強制しないでください。

## 5. .. メカニックスと260ピンリスト {#5-mechanics-and-260-pin-list}

モジュールは260ピンSO-DIMMのコネクターat0.5mmピッチが付いている69.6×45mmを測定します。 ベアボードのデッサン show1.20±0.12mm PCBの厚さおよび2.40mm/1.25mm 2つの側面の最高のコンポーネントの高さ。 ヒートシンクとソケットを使用可能に。寸法はmmです。

![ベアトップとサイド、図2-1/2-2](/assets/rk182x/sodimm-bare-top-side.webp)
![底面とヒートシンクの上/側、図2〜2〜2](/assets/rk182x/sodimm-bottom-heatsink.webp)
![ヒートシンク底、図2.2-6](/assets/rk182x/sodimm-heatsink-bottom.webp)

完全な260ピンリスト。 マウス名、RSVD、NC、およびソースのダブルスラッシュをピン195に保存します。

| ピン | 元の信号の名前 |
|---|---|
| 1 | `GND` |
| 2 | `GND` |
| 3 | `RSVD` |
| 4 | `RSVD` |
| 5 | `RSVD` |
| 6 | `RSVD` |
| 7 | `GND` |
| 8 | `GND` |
| 9 | `RSVD` |
| 10 | `RSVD` |
| 11 | `RSVD` |
| 12 | `RSVD` |
| 13 | `GND` |
| 14 | `GND` |
| 15 | `RSVD` |
| 16 | `RSVD` |
| 17 | `RSVD` |
| 18 | `RSVD` |
| 19 | `GND` |
| 20 | `GND` |
| 21 | `3.3V OUT` |
| 22 | `RSVD` |
| 23 | `3.3V OUT` |
| 24 | `RSVD` |
| 25 | `GND` |
| 26 | `GND` |
| 27 | `1.8V OUT` |
| 28 | `RSVD` |
| 29 | `1.8V OUT` |
| 30 | `RSVD` |
| 31 | `GND` |
| 32 | `GND` |
| 33 | `VCCIO2_IN` |
| 34 | `RSVD` |
| 35 | `VCCIO3_IN` |
| 36 | `RSVD` |
| 37 | `GND` |
| 38 | `GND` |
| 39 | `RSVD` |
| 40 | `RSVD` |
| 41 | `RSVD` |
| 42 | `RSVD` |
| 43 | `GND` |
| 44 | `GND` |
| 45 | `RSVD` |
| 46 | `RSVD` |
| 47 | `RSVD` |
| 48 | `RSVD` |
| 49 | `GND` |
| 50 | `GND` |
| 51 | `RSVD` |
| 52 | `RSVD` |
| 53 | `RSVD` |
| 54 | `RSVD` |
| 55 | `GND` |
| 56 | `GND` |
| 57 | `RSVD` |
| 58 | `RSVD` |
| 59 | `RSVD` |
| 60 | `RSVD` |
| 61 | `GND` |
| 62 | `GND` |
| 63 | `RSVD` |
| 64 | `RSVD` |
| 65 | `RSVD` |
| 66 | `RSVD` |
| 67 | `GND` |
| 68 | `GND` |
| 69 | `RSVD` |
| 70 | `RSVD` |
| 71 | `RSVD` |
| 72 | `RSVD` |
| 73 | `GND` |
| 74 | `GND` |
| 75 | `RSVD` |
| 76 | `RSVD` |
| 77 | `RSVD` |
| 78 | `RSVD` |
| 79 | `GND` |
| 80 | `GND` |
| 81 | `RSVD` |
| 82 | `RSVD` |
| 83 | `RSVD` |
| 84 | `RSVD` |
| 85 | `GND` |
| 86 | `GND` |
| 87 | `USB0_DRD_VBUSDET` |
| 88 | `RSVD` |
| 89 | `ETH_TXD0/PCIE1_WAKEN_M2/PWM_CH0_M1/SPI0_MOSI_M2/GPIO1_A6_d` |
| 90 | `RSVD` |
| 91 | `ETH_TXCTL/PCIE1_CLKREQN_M2/SPI0_CLK_M2/GPIO1_B2_d` |
| 92 | `RSVD` |
| 93 | `ETH_TXD1/PCIE1_PERSTN_M2/SPI0_MISO_M2/GPIO1_A7_d` |
| 94 | `RSVD` |
| 95 | `ETH_RXD0/SPI0_CS0N_M2/GPIO1_B4_d` |
| 96 | `RSVD` |
| 97 | `ETH_RXD1/SPI0_CS1N_M2/GPIO1_B5_d` |
| 98 | `RSVD` |
| 99 | `SARADC_IN6/PCIE0_PERSTN_M1/I2C4_SCL_M0/SAI_SDI2_M2/UART2_TX_M0/PWM_CH6_M2/GPIO1_D6_d` |
| 100 | `RSVD` |
| 101 | `SARADC_IN7/PCIE0_WAKEN_M1/I2C4_SDA_M0/SAI_SDI3_M2/UART2_RX_M0/PWM_CH7_M2/GPIO1_D7_d` |
| 102 | `GND` |
| 103 | `RSVD` |
| 104 | `ETH_TXD2/SPI1_MOSI_M2/GPIO1_B0_d` |
| 105 | `RSVD` |
| 106 | `ETH_TXCLK/I2C1_SCL_M1/SPI1_CLK_M2/GPIO1_B3_d` |
| 107 | `GND` |
| 108 | `ETH_TXD3/SPI1_MISO_M2/GPIO1_B1_d` |
| 109 | `USB0_DRD_DM` |
| 110 | `ETH_RXD2/I2C1_SDA_M1/SPI1_CS0N_M2/GPIO1_B6_d` |
| 111 | `USB0_DRD_DP` |
| 112 | `ETH_RXD3/I2C4_SCL_M1/SPI1_CS1N_M2/GPIO1_B7_d` |
| 113 | `GND` |
| 114 | `RSVD` |
| 115 | `USB1_DRD_DM` |
| 116 | `RSVD` |
| 117 | `USB1_DRD_DP` |
| 118 | `SARADC_IN5/PCIE0_CLKREQN_M1/SAI_SDI1_M2/SPI0_CS1N_M1/GPIO1_D5_d` |
| 119 | `GND` |
| 120 | `RSVD` |
| 121 | `RSVD` |
| 122 | `RSVD` |
| 123 | `RSVD` |
| 124 | `ETH_RXCTL/PCIE0_WAKEN_M2/GPIO1_C0_d` |
| 125 | `GND` |
| 126 | `ETH_RXCLK/I2C4_SDA_M1/GPIO1_C1_d` |
| 127 | `USB0_DRD_ID` |
| 128 | `ETH_MDC/PCIE0_PERSTN_M2/GPIO1_C2_d` |
| 129 | `GND` |
| 130 | `ETH_MDIO/PCIE0_CLKREQN_M2/GPIO1_C3_d` |
| 131 | `PCIE0_RXN/USB0_DRD_SSRXN_M0` |
| 132 | `GND` |
| 133 | `PCIE0_RXP/USB0_DRD_SSRXP_M0` |
| 134 | `PCIE0_TXN/USB0_DRD_SSTXN_M0` |
| 135 | `GND` |
| 136 | `PCIE0_TXP/USB0_DRD_SSTXP_M0` |
| 137 | `RSVD` |
| 138 | `GND` |
| 139 | `RSVD` |
| 140 | `RSVD` |
| 141 | `GND` |
| 142 | `RSVD` |
| 143 | `RSVD` |
| 144 | `GND` |
| 145 | `RSVD` |
| 146 | `GND` |
| 147 | `GND` |
| 148 | `RSVD` |
| 149 | `RSVD` |
| 150 | `RSVD` |
| 151 | `RSVD` |
| 152 | `GND` |
| 153 | `GND` |
| 154 | `RSVD` |
| 155 | `RSVD` |
| 156 | `RSVD` |
| 157 | `RSVD` |
| 158 | `GND` |
| 159 | `GND` |
| 160 | `PCIE0_REFCLKN` |
| 161 | `PCIE1_RXN/USB0_DRD_SSRXN_M1` |
| 162 | `PCIE0_REFCLKP` |
| 163 | `PCIE1_RXP/USB0_DRD_SSRXP_M1` |
| 164 | `GND` |
| 165 | `GND` |
| 166 | `PCIE1_TXN/USB0_DRD_SSTXN_M1` |
| 167 | `RSVD` |
| 168 | `PCIE1_TXP/USB0_DRD_SSTXP_M1` |
| 169 | `RSVD` |
| 170 | `GND` |
| 171 | `GND` |
| 172 | `RSVD` |
| 173 | `PCIE1_REFCLKN` |
| 174 | `RSVD` |
| 175 | `PCIE1_REFCLKP` |
| 176 | `GND` |
| 177 | `GND` |
| 178 | `RSVD` |
| 179 | `I2C2_SCL_M0/UART1_CTSN_M0/PCIE0_WAKEN_M0/SMBUS_ALERT_M0/SAI_SDI0_M0/SAI_SDO3_M0/GPIO0_B5_d` |
| 180 | `PCIE0_CLKREQN_M0/SAI_LRCK_M0/GPIO0_B7_d` |
| 181 | `I2C2_SDA_M0/UART1_RTSN_M0/PCIE0_PERSTN_M0/SAI_SCLK_M0/GPIO0_B6_d` |
| 182 | `RSVD` |
| 183 | `RSVD` |
| 184 | `RSVD` |
| 185 | `ETH_CLK_25M_OUT/I2C2_SCL_M1/SAI_SDO2_M2/UART2_CTSN_M0/SPI1_CS1N_M1/GPIO1_C4_d` |
| 186 | `RSVD` |
| 187 | `ETH_MCLK/I2C2_SDA_M1/SAI_SDO1_M2/UART2_RTSN_M0/PWM_CH0_M2/SPI1_MOSI_M1/GPIO1_C5_d` |
| 188 | `RSVD` |
| 189 | `SARADC_IN2/SMBUS_SCL_M1/I2C3_SCL_M1/SAI_SDO3_M2/UART1_TX_M1/PWM_CH6_M1/SPI0_MOSI_M1/GPIO1_D2_d` |
| 190 | `RSVD` |
| 191 | `SARADC_IN3/SMBUS_SDA_M1/I2C3_SDA_M1/UART1_RX_M1/PWM_CH7_M1/SPI0_MISO_M1/GPIO1_D3_d` |
| 192 | `RSVD` |
| 193 | `SARADC_IN4/SMBUS_ALERT_M1/SAI_SDO0_M2/UART1_CTSN_M1/SPI0_CS0N_M1/GPIO1_D4_d` |
| 194 | `RSVD` |
| 195 | `PCIE1_CLKREQN_M0/SAI_SDI0_M2/UART1_RTSN_M1//SPI0_CLK_M1/GPIO1_D1_d` |
| 196 | `RSVD` |
| 197 | `ETH_PPSTRIG/PCIE1_PERSTN_M0/SAI_LRCK_M2/SPI1_CLK_M1/GPIO1_D0_d` |
| 198 | `RSVD` |
| 199 | `ETH_PPSCLK/PCIE1_WAKEN_M0/SAI_SCLK_M2/SPI1_CS0N_M1/GPIO1_C7_d` |
| 200 | `GND` |
| 201 | `GND` |
| 202 | `RSVD` |
| 203 | `JTAG_TCK_M0/UART1_TX_M0_d` |
| 204 | `RSVD` |
| 205 | `JTAG_TMS_M0/UART1_RX_M0_d` |
| 206 | `I2C3_SCL_M0/PWM_CH6_M0/SPI1_CLK_M0/SMBUS_SCL_M0/SAI_SDI2_M0/SAI_SDO1_M0/GPIO0_B3_d` |
| 207 | `RSVD` |
| 208 | `I2C3_SDA_M0/PWM_CH7_M0/SPI1_MOSI_M0/SMBUS_SDA_M0/SAI_SDI1_M0/SAI_SDO2_M0/GPIO0_B4_d` |
| 209 | `RSVD` |
| 210 | `RSVD` |
| 211 | `ETH_PTP_REFCLK/SAI_MCLK_M2/SPI1_MISO_M1/GPIO1_C6_d` |
| 212 | `RSVD` |
| 213 | `RSVD` |
| 214 | `SARADC_IN0_BOOT` |
| 215 | `RSVD` |
| 216 | `RSVD` |
| 217 | `NC(MODULE_ID)` |
| 218 | `PWR_CTRL1/PWM_CH0_M0/SPI1_CS1N_M0/GPIO0_A3_d` |
| 219 | `SDMMC_D0/SAI_SDO2_M1/UART1_CTSN_M2/GPIO0_D2_u` |
| 220 | `SDMMC_D7/I2C2_SDA_M2/SAI_SDO0_M1/UART2_RTSN_M2/PCIE1_WAKEN_M1/GPIO1_A1_u` |
| 221 | `SDMMC_D1/SAI_SDO3_M1/UART1_RTSN_M2/GPIO0_D3_u` |
| 222 | `SDMMC_D6/I2C2_SCL_M2/SAI_SDI0_M1/UART2_CTSN_M2/SMBUS_ALERT_M2/GPIO1_A0_u` |
| 223 | `SDMMC_D2/SAI_SDI2_M1/UART1_TX_M2/GPIO0_D4_u` |
| 224 | `SDMMC_D5/I2C4_SDA_M2/SAI_LRCK_M1/UART2_RX_M2/SMBUS_SDA_M2/GPIO0_D7_u` |
| 225 | `SDMMC_D3/SAI_SDI3_M1/UART1_RX_M2/GPIO0_D5_u` |
| 226 | `SDMMC_D4/I2C4_SCL_M2/SAI_SCLK_M1/UART2_TX_M2/SMBUS_SCL_M2/GPIO0_D6_u` |
| 227 | `SDMMC_CMD/GPIO1_A2_u` |
| 228 | `RSVD` |
| 229 | `SDMMC_CLK_OUT/SAI_SDO1_M1/GPIO1_A3_d` |
| 230 | `RSVD` |
| 231 | `GND` |
| 232 | `SDMMC_RSTN/I2C3_SCL_M2/SAI_SDI1_M1/PCIE1_PERSTN_M1/GPIO1_A4_u` |
| 233 | `RSVD` |
| 234 | `SDMMC_DETN/I2C3_SDA_M2/SAI_MCLK_M1/PCIE1_CLKREQN_M1/GPIO1_A5_u` |
| 235 | `RSVD` |
| 236 | `JTAG_TCK_M1/UART0_TX_u` |
| 237 | `POWER_EN_IN` |
| 238 | `JTAG_TMS_M1/UART0_RX_u` |
| 239 | `RESETN_IN_u` |
| 240 | `Sleep/Wake(GPIO0_A0)_d` |
| 241 | `GND` |
| 242 | `GND` |
| 243 | `GND` |
| 244 | `GND` |
| 245 | `GND` |
| 246 | `GND` |
| 247 | `GND` |
| 248 | `GND` |
| 249 | `GND` |
| 250 | `GND` |
| 251 | `VCC_IN` |
| 252 | `VCC_IN` |
| 253 | `VCC_IN` |
| 254 | `VCC_IN` |
| 255 | `VCC_IN` |
| 256 | `VCC_IN` |
| 257 | `VCC_IN` |
| 258 | `VCC_IN` |
| 259 | `VCC_IN` |
| 260 | `VCC_IN` |

## 6. .. 電力、制御および操作条件 {#6-power-control-and-operating-conditions}

VCC_IN は、ピン251〜260 を占めています。 POWER_EN_IN237は、高音/低音、100kΩプルダウンと入力タイプ1.5VからVCC_INです。 RESETN_IN239は活動的な低いwith1kΩのプルアップ3.3Vです。 Sleep/Wake240 は、オプション3.3V-domain GPIO です。 SARADC_IN0_BOOT214のハッシュ10kΩのプルアップ1.8V。 MODULE_ID217は、予約・未使用のサービスです。

ピン21/23出力3.3Vおよび27/29出力1.8V、主にVCCIO2/VCCIO3および関連周辺機器;ピン33/35は入力です。 外部負荷はVCC_INの要求を高めます。 関連するGPIO0ピンは、固定3.3Vを使用します。 SDMMCグループGPIO0_D2を介してGPIO1_A5は、VCCIO2を使用しています。 GPIO1_A6-GPIO1_D7グループは、VCCIO3を使用しています。 ソースのフルメンバーシップをチェック Table2-4.

| パラメーター/条件 | 分 | タイプ | マックス | ユニット |
|---|---|---|---|---|
| 操作入力電圧 | 8.0 | 12.0 | 14.4 | V |
| 供給の流れ | 4.0 | - | 5.0 | A |
| 3.3V出力ピーク電流 | - | - | 0.8 | A |
| 1.8V出力ピーク電流 | - | - | 0.3 | A |
| VCCIO1.8Vドメイン | 1.62 | 1.8 | 1.98 | V |
| VCCIO3.3Vドメイン | 2.97 | 3.3 | 3.63 | V |
| 保管温度 | -20 | - | 70 | °C |
| 貯蔵の湿気、非凝縮 | 30 | - | 70 | % |
| 周囲の作動温度 | TBD | 25 | TBD | °C |
| 推奨接合温度 | - | - | 95 | °C |
| 絶対 VCC_IN | -0.3 | - | 18 | V |
| 絶対的な VCCIO | -0.3 | - | 3.8 | V |
| 絶対接合温度 | NA | - | 105 | °C |
| 出力電圧正確さ | -3 | - | 3 | % |

The4-5A 供給電流エントリは、すべてのモードで一定の消費の要求ではありません。 ソースは、典型的な0.5Aソケット接触定格を考慮して12Vを推薦し、供給能力が40Wを超える場合、各連絡先は0.5A以下でなければなりません。 供給のサイジングのための平均的な推論力は不十分です。

## 7. . 修正問題、SARADCおよび熱限界 {#7-revision-issues-saradc-and-thermal-limits}

- ファイル名 date20251016、Rev1.1/August2025、リビジョン履歴のみ2025-08-20 Rev1.0: 出版物の日付や完全リビジョン履歴が不満です。
- SARADCは、起動選択を含む7つのチャネルを言います, 13ビット, まで2MS /秒; 図は言う×6; 表3-6は8つのチャンネルと典型的な1MS /秒, ENOB11.2典型的な/13最大。 すべてのステートメントは、明確な保留資格を維持します。
- アナログ範囲は、別途3.3Vの0-1.8Vであり、保証された測定範囲ではありません。 DNLは±1/±3LSBおよびINL±2/±6LSBの典型的な/最高です;SINAD69.2dB、THD77.3dB。 条件はfS=1MS/s、fclk=24MHz;SINADはまたfOUT=1.17KHzをリストします。
- Table3-7 は、`Tx de-emphasis level ratio` と 80-120ohm をペアリングします。 ワーディング/ユニットは確認が必要です。 AC カップリング75-200nFおよび UI399.88–400.12ps はモードのコンテキストを、あらゆる速度に適用要求しません要求します。
- 推奨接合最大 IS95°C; 絶対定格105°C。 周囲の動作制限はTBDです。 保管温度は動作温度ではありません。
- Chapter4は、ここで供給されていない別のサーマルデザインガイドを参照するだけです。 冷却選択と電源モードは、そのことから再構築することはできません。

## 8. . ArmSoM の統合前 {#8-before-armsom-integration}

ホストRC / USBホスト、コネクタ、レベル、ドライバ、ファームウェア、RKNN3、モデル変換と冷却を確認します。 RKNN-Toolkit2/RK3588 のオンボードNPU の展開を RK182X と等しくしないでください。 AIM7/Sige7/LM7は、プラグインの互換性主張を検証していない評価の方向です。


## 関連文書 {#related-documentation}

- [RK182X M.2 モジュール:20 TOPS、3B/7Bモデルとデュアルパワー入力](/ja/articles/rk182x-m2-module-guide/)
- [ArmSoM Docs](https://docs.armsom.org/)
