---
title: RK3588 USBの開発者ガイド:ハードウェア、PHY力、DTSおよびタイプC
description: 'RK3588 USB 開発者ガイド: ハードウェア、PHY 力、DTS および Type-C · CN/EN V1.3.0'
excerpt: RK3588 USBの開発者ガイド:ハードウェア、PHY力、DTSおよびタイプC
translation_key: 169-rockchip-rk3588-usb
slug: 169-rockchip-rk3588-usb
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RK3588
- USB
- タイプC
- PHY
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

プラットフォーム参照:RK3588/RK3588S (CN/EN V1.3.0)、カーネルベースラインLinux-5.10 +の完全ベンダーUSB材料。 コントローラ/PHYハードウェア、電源、インターフェースオプション、DTS設定を製品固有のUSB開発用に説明しています。 マッチングArmSoM基板とSDK/BSPの確認がされていないため、ハードウェア検証は行いません。 回路図、SoC/kernel、ドライバパッチ、PHYサプライ、GPIO、PDコントローラ、ポート配線を確認します。 電源テーブル、コマンド、信号例は、ArmSoM測定ではなく、ベンダー材料です。 ZHは中国資源の図を使用します;EN/RU/DEは英語の源図を使用します。 ソースの相違と一意のコードは、無声に混合されていない保存されます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.5; unit 0 -->

## 1. . RK3588 USBのコントローラーおよびPHYの紹介 {#1-rk3588-usb-controller-and-phy-introduction}

<!-- en PDF p.5; unit 1 -->

RK3588は5つの独立したUSBのコントローラーを、下記のもの支えます:2 USB 2.0 HOSTのコントローラー、2 USB 3.1 OTGのコントローラーおよび1 USB 3.1のHOSTのコントローラー。 RK3588SはRK3588と比較して1つのより少ないUSB 3.1 OTGのコントローラーを備えています。 下記の表1にUSBコントローラーの特定のタイプが示されます。 USB コントローラーの詳細な特性については、RK3588データシートを参照してください。 表1 RK3588 USBのコントローラーのリスト

<!-- en PDF p.5; unit 2 -->

| チップ/コントローラー | USB 2.0 のポスト(EHCI&OHCI) | USB 3.1 OTG (DWC3&xHCI) | USB 3.1 ホスト(xHCI) |
| --- | --- | --- | --- |
| RK3588 | 2 | 2 | 1 |
| RK3588S | 2 | 1 | 1 |

<!-- en PDF p.5; unit 3 -->

RK3588は7つの独立したUSB PHYsを、下記のもの支えます:4 USB 2.0 PHYs、2 USB 3.1/DPのコンボPHYsおよび1 USB <!--- en PDF p.5;単位4 --> 3.1/SATA/PCIeのコンボPHY。 RK3588Sに1つのより少しUSB 2.0 PHYおよび1つのより少しUSB 3.1/DPのコンボPHYがRK3588と比較しました。 表2 RK3588 USB PHYサポート リスト

<!-- en PDF p.5; unit 5 -->

| チップ/PHY | USB 2.0 の PHY | USB3.1/DPのコンボフィー | USB 3.1/SATA/PCIeのコンボフィー |
| --- | --- | --- | --- |
| RK3588 | 4 [1×ポート] | 2 | 1 |
| RK3588S | 3 [1×ポート] | 1 | 1 |

<!-- en PDF p.5; unit 6 -->

注:

<!-- en PDF p.5; unit 7 -->

1. 表では、N は N 独立した USB のコントローラーおよび USB PHYs のためのサポートを示します;

<!-- en PDF p.5; unit 8 -->

2. 表では、[1×ポート]は1つのPHYが1つのUSBポートだけをサポートすることを示します。

<!-- en PDF p.5; unit 9 -->

3. 表では、USB コントローラーが EHCI コントローラーと OHCI コントローラーを統合していることを示します。 「DWC3&xHCI」 は USB コントローラーが DWC3 コントローラーと xHCI コントローラーを統合したことを示しています。

<!-- en PDF p.5; unit 10 -->

4. USB 3.1 Gen1の物理的な層の移動率は5Gbpsであり、USB 2.0の物理的な層の移動率は480Mbpsです;

<!-- en PDF p.5; unit 11 -->

5. USB 3.1/DP のコンボ PHY は 4 つの x レーンを支えます、同時に USB 3.1 + DP 2 x レーンを支えます;

<!-- en PDF p.5; unit 12 -->

6. USB 3.1/SATA/PCIe のコンボ PHY は 1 つの作業モードを一度だけサポートできます。つまり、USB3.1 インターフェイスは SATA/PCIe インターフェイスと相互に排他的です; 表 3 RK3588 USB のコントローラーおよび PHY の関係

<!-- en PDF p.6; unit 13 -->

| USBインターフェイス名(回路図) | USB のコントローラー | USB の PHY |
| --- | --- | --- |
| TYPEC0 | OTG0 (DWC3&xHCI) | USB3.1/DP のコンボPHY0 + USB2.0 PHY0 |
| TYPEC1 | OTG1 (DWC3&xHCI) | USB3.1/DP のコンボPHY1 + USB2.0 PHY1 |
| USB20_HOST0 | USB2.0 HOST0 (EHCI&OHCI) の | USB2.0 PHY2 |
| USB20_HOST1 | USB2.0 HOST1 (EHCI&OHCI) の | USB2.0 PHY3 |
| USB30_2 | USB3.1 HOST2 (xHCI) | USB3.1/SATA/PCIeのコンボPHY2 |

<!-- en PDF p.6; unit 14 -->

RK3588 USBのコントローラーおよび破片側のUSBのデータ転送ピン 通信は次テーブル4で示されます。 表4 RK3588 USBのコントローラーおよびUSB Pinの対応

<!-- en PDF p.6; unit 15 -->

| USB のコントローラー/ピン | RK3588 USBのデータ ピン |
| --- | --- |
| USB 2.0 HOST0 | USB20_HOST0_DP/USB20_HOST0_DM |
| USB 2.0 HOST1 | USB20_HOST1_DP/USB20_HOST1_DM |
| USB 3.1 OTG0 | TYPEC0_USB20_OTG_DP/TYPEC0_USB20_OTG_DM, TYPEC0_SSRX1P/TYPEC0_SSRX1N, TYPEC0_SSTX1P/TYPEC0_SSTX1N, TYPEC0_SSRX2P/TYPEC0_SSRX2N, TYPEC0_SSTX2P/TYPEC0_SSTX2N |
| USB 3.1 OTG1 | TYPEC1_USB20_OTG_DP/TYPEC1_USB20_OTG_DM, TYPEC1_SSRX1P/TYPEC1_SSRX1N, TYPEC1_SSTX1P/TYPEC1_SSTX1N TYPEC1_SSRX2P/TYPEC1_SSRX2N, TYPEC1_SSTX2P/TYPEC1_SSTX2N |
| USB 3.1 HOST2 | USB30_2_SSTXP/USB30_2_SSTXN USB30_2_SSRXP/USB30_2_SSRXN |

<!-- en PDF p.6; unit 16 -->

RK3588 USB コントローラーと PHY の内部接続関係、および対応する一般的な USB 物理的なインターフェイスは、図 1 で示されます。

<!-- en PDF p.7; unit 17 -->

![英語版テクニカルフィギュア・PDF p.7](/docs/rockchip-rk3588-usb/assets/en-p007-figure-01.webp)

<!-- en PDF p.7; unit 18 -->

図1 RK3588 USBコントローラーとPHY接続図1から、図1から見ることができます。

<!-- en PDF p.7; unit 19 -->

1. RK3588は2つの十分に機能的なタイプCインターフェイス、2タイプA USB 2.0インターフェイスおよび1つのタイプA USB 3.1インターフェイスだけ(USB 2.0と後方互換性無し)支えます。

<!-- en PDF p.7; unit 20 -->

2. USB 3.1 OTG コントローラーと DP コントローラーは、USB3.1/DP のコンボ PHY を共有します。これは、完全に機能的な Type-C インターフェイスを形成するか、または別々に使用することができます(例えば、一般的な Type-A USB 3.1 インターフェイス + DP インターフェイス [2 x レーン]);

<!-- en PDF p.7; unit 21 -->

3. USB 3.1 HOST_2 コントローラーは USB 3.1 の機能だけを支え、USB 2.0 を(USB 2.0 PHY がないので)支えません。 USB 3.1 HOST2はUSB 2.0 HOST_0かUSB <!--- と結合することができます PDF p.7; ユニット22 - > 2.0 HOST_1の完全なタイプA USB 3.1インターフェイスを形成します。

<!-- en PDF p.7; unit 23 -->

4. USB 3.1/DP のコンボ PHY は USB 3.1 Gen1 だけを支え、USB <!-- と後方互換性がありません PDF p.7; ユニット 24 --> 2.0. そのため、チップの内部設計では、USB 2.0 PHYと組み合わせて、完全なUSB 3.1プロトコル機能をサポートします。 それらの中で、USB 3.1/DPのコンボPHY0はUSB2 PHY0と結合して固定され、USB 3.1/DPのコンボPHY1はUSB2 PHY1と組み合わせて固定されます;

<!-- en PDF p.7; unit 25 -->

5. USB 3.1/SATA/PCIe のコンボ PHY は USB 3.1 Gen1 だけを支え、USB 2.0 と後方互換性がありません。 また、チップの内部設計ではUSB2 PHYと組み合わせてはいけません。 そのため、USB3 HOST_2は、完全なUSB 3.1プロトコル機能をサポートするUSB2 HOST_0/1インターフェイス(選択)と組み合わせる必要があります。

<!-- en PDF p.7; unit 26 -->

6. RK3588およびRK3588SのUSBモジュール間の相違はRK3588Sに1つのより少しのタイプC1 (すなわち、1 USB 3.1 OTGのコントローラー+ 1 DPのコントローラー+ 1 USB3.1/DPのコンボPHY + 1 USB 2.0 PHY)がRK3588と比較したことをです;

<!-- en PDF p.8; unit 27 -->

RK3588 USB がサポートするインタフェースの種類は、図1 で説明する Type-C/A USB インターフェイスタイプに制限されていないことに注意してください。ただし、Type-C USB <!--- en PDF p.8; ユニット 28 --> 2.0/3.1、Type-A USB 2.0/3.1、マイクロ USB 2.0/3.1 など、すべての一般的な USB インターフェイスをサポートできます。 特定の情報については、RK3588 USB対応インターフェースタイプを参照してください。 異なるUSB回路設計とインタフェースタイプに適応するために、Linux-5.10カーネルUSBドライバはソフトウェア互換になっています。 開発者は、対応するUSBインターフェース機能を有効にするため、製品USBハードウェア回路に従ってLinux USB DTSを正しく設定する必要があります。 詳細なUSB DTS設定方法は、RK3588 USB DTSの設定を参照してください。

<!-- en PDF p.8; unit 29 -->

## 2. . RK3588 USBはインターフェイス タイプを支えました {#2-rk3588-usb-supported-interface-types}

<!-- en PDF p.8; unit 30 -->

RK3588 USBは、以下の図2に示すように一般的なUSBインタフェースタイプをサポートすることができます。 製品の設計時、USBハードウェア回路は、実際のアプリケーションシナリオ要件に応じて柔軟に設計でき、Linux USB DTS が適応する限り。

<!-- en PDF p.8; unit 31 -->

![英語版テクニカルフィギュア・PDF p.8](/docs/rockchip-rk3588-usb/assets/en-p008-figure-01.webp)

<!-- en PDF p.8; unit 32 -->

図2 USBインターフェースタイプ

<!-- en PDF p.8; unit 33 -->

### 2.1 タイプCインターフェイスタイプ {#21-type-c-interface-types}

<!-- en PDF p.8; unit 34 -->

#### 2.1.1 タイプC USB 3.1/DP のフル機能インターフェイス {#211-type-c-usb-31dp-full-function-interface}

<!-- en PDF p.8; unit 35 -->

RK3588 Type-C0/1は、特定のハードウェア回路設計のために、図3で示すように、Type-Cインターフェイス[1]のフル機能をサポートすることができます。 参照してください タイプ-C USB 3.1/DP 完全な機能ハードウェア回路。 主な対応機能は、Type-C PD(外部タイプCコントローラーチップ)のサポートをUSB 3.1 Gen1 5Gbpsデータ転送サポートする DP代替モードのサポート

<!-- en PDF p.9; unit 36 -->

![英語版テクニカルフィギュア・PDF p.9](/docs/rockchip-rk3588-usb/assets/en-p009-figure-01.webp)

<!-- en PDF p.9; unit 37 -->

図3 Type-C USB 3.1/DPインターフェイス

<!-- en PDF p.9; unit 38 -->

![英語版テクニカルフィギュア・PDF p.9](/docs/rockchip-rk3588-usb/assets/en-p009-figure-02.webp)

<!-- en PDF p.9; unit 39 -->

図4 ピン定義タイプCインタフェーステーブル5の記述-Cインターフェイス

<!-- en PDF p.10; unit 40 -->

| ピン | 名前 | 説明 | ピン | 名前 | 説明 |
| --- | --- | --- | --- | --- | --- |
| A1 | GND | グラウンド | B12 | GND | グラウンド |
| A2 | ステンレス1 | 超高速差動信号 TX1+ | B11 | ステンレススケップ1 | 超高速差動信号 RX1+ |
| A3 | ステンレス1 | 超高速差動信号 TX1- | B10 | SSRXn1の特長 | 超高速差動信号 RX1- |
| A4 | VBUS | USBバスの電力 | B9 | VBUS | USBバスの電力 |
| A5 | CC1 | 構成チャネル | B8 | SBU2 | サイドバンド使用(SBU) |
| A6 | ドップ1 | USB 2.0の差動信号D1+ | B7 | ダン2 | USB 2.0の差動信号D2- |
| A7 | ダン1 | USB 2.0の差動信号D1- | B6 | ドップ2 | USB 2.0の差動信号D2+ |
| A8 | SBU1 | サイドバンド使用(SBU) | B5 | CC2 | 構成チャネル |
| A9 | VBUS | USBバスの電力 | B4 | VBUS | USBバスの電力 |
| A10 | ステンレススケルン2 | 超高速差動信号 RX2- | B3 | ステンレス2 | 超高速差動信号 TX2- |
| A11 | ステンレススケジューリング2 | 超高速差動信号 RX2+ | B2 | ステンレス2 | 超高速差動信号 TX2+ |
| A12 | GND | グラウンド | B1 | GND | グラウンド |

<!-- en PDF p.10; unit 41 -->

表6 RK3588タイプC0とタイプCインターフェイス間の関係の関係

<!-- en PDF p.11; unit 42 -->

| RK3588のタイプC0ピン | タイプCインターフェイス ピン | 関係の記述 |
| --- | --- | --- |
| TYPEC0_SSRX1P/DP0_TX0P TYPEC0_SSRX1N/DP0_TX0N | B10/B11 | RK3588 USBDP PHY lane0に接続されて、USB 3.1 RxかDP Txのために使用することができます |
| TYPEC0_SSTX1P/DP0_TX1P TYPEC0_SSTX1N/DP0_TX1N | A2/A3 | RK3588 USBDP PHY lane1に接続されて、USB 3.1 TxかDP Txのために使用することができます |
| TYPEC0_SSRX2P/DP0_TX2P TYPEC0_SSRX2N/DP0_TX2N | A10/A11 | RK3588 USBDP PHY lane2に接続されて、USB 3.1 RxかDP Txのために使用することができます |
| TYPEC0_SSTX2P/DP0_TX3P TYPEC0_SSTX2N/DP0_TX3N | B2/B3 | RK3588 USBDP PHY lane3に接続されて、USB 3.1 TxかDP Txのために使用することができます |
| TYPEC0_OTG_DP/DM | A6/A7, B6/B7 | A6とB6が並列するRK3588 TYPEC0_OTG_DP/DMに接続すると、A7とB7が並行されます。 |
| TYPEC0_SBU1/TYPEC0_SBU2 | A8/B8 | DPの交流モードだけに使用するRK3588 USBDP PHY AUXに接続される、 |
| TYPEC0_SBU1_DC/TYPEC0_SBU2_DC | A8/B8 | DP AUX伝送中にプルアップのソフトウェア制御に使用されるRK3588 GPIOに接続。 GPIOのデフォルトプルアップとプルダウン方法の要件なし |
| TYPEC0_CC1/TYPEC0_CC2 | A5/B5 | 外部タイプCコントローラチップ(HUSB311/FUSB302)に接続し、R3588 SoCに接続されていない |

<!-- en PDF p.11; unit 43 -->

#### 2.1.2 Type-C to Type-A USB 3.1/DP インターフェース {#212-type-c-to-type-a-usb-31dp-interface}

<!-- en PDF p.11; unit 44 -->

RK3588 Type-C0/1は、別々のType-A USB 3.1インターフェイスとDPインターフェイスに分割できます。 特定のハードウェア回路設計については、Type-C から Type-A USB 3.1/DP ハードウェア回路を参照してください。 型CをType-A USB 3.1/DPインターフェイスの設計に取込む RK3588 EVB2 として例えば: タイプC0: Type-A USB 3.1 (USBDP PHY0's lane0/1 を使用して) + DP 1.4 (USBDP PHY0 の lane2/3 を使用して) Type-C1: Type-A USB 3.1 (USBDP PHY1のlane0/1を使用して) + VGAへのDP(USBDP PHY1のlane2/3を使用して)注記:理論では、ハードウェアはレーン2/3を使用するためにType-A USB 3.1を割り当て、および DPはlane0/1を使用するようにすることができます ソフトウェアは、適応のためのLinux usbdp_phyノードの属性ロックチップ、dp-lane-mux を変更するだけです。

<!-- en PDF p.12; unit 45 -->

#### 2.1.3 Type-C to Type-A USB 2.0/DP インターフェース {#213-type-c-to-type-a-usb-20dp-interface}

<!-- en PDF p.12; unit 46 -->

RK3588 Type-C0/1は、別々のType-A USB 2.0インターフェイスとDP(4 xレーン)インターフェースに分割できます。 特定のハードウェア回路設計については、Type-C から Type-A USB 2.0/DP ハードウェア回路を参照してください。 たとえば、RK3588 NVR DEMOボードのType-C1からType-A USB 2.0/DPインターフェイス設計にC1をとります。 Type-C1: Type-A USB 2.0(USBDP PHYは使用していません)+ DP 4 x lane to HDMI2.0 (USBDP PHY1のレーン0/1/2/3を使用して)

<!-- en PDF p.12; unit 47 -->

#### 2.1.4 タイプC USB 2.0 インターフェイスだけ {#214-type-c-usb-20-only-interface}

<!-- en PDF p.12; unit 48 -->

RK3588 Type-C0/1は、Type-C USB 2.0 のみインターフェイスに簡略化できます。 図5に示すように:Type-C PD(外部タイプCコントローラーチップが必要)をサポートUSB 2.0 480Mbpsデータ転送はDPの代替モードをサポートしていません。この設計アプローチは、主にハードウェア回路の設計を簡素化することを目的としていますが、最大のUSB転送速度を減らすでしょう。 また、このインターフェース設計に対応するためには、Linux USB DTS への大きな変更が必要です。 設定は、DTS のみの Type-C USB 2.0 を参照してください。

<!-- en PDF p.12; unit 49 -->

![英語版テクニカルフィギュア・PDF p.12](/docs/rockchip-rk3588-usb/assets/en-p012-figure-01.webp)

<!-- en PDF p.12; unit 50 -->

図5 Type-C USB 2.0 インターフェイスのみ

<!-- en PDF p.13; unit 51 -->

### 2.2 Type-A インターフェイスタイプ {#22-type-a-interface-type}

<!-- en PDF p.13; unit 52 -->

#### 2.2.1 タイプ-A USB 3.1 インターフェイス {#221-type-a-usb-31-interface}

<!-- en PDF p.13; unit 53 -->

RK3588は、タイプC0からタイプA USB 3.1 Type-C1へタイプA USB 3.1 Type-C1へ、Type-A USB 3.1 USB3_HOST2 + USB 2.0 HOST0/1 まで対応可能です。詳細なハードウェア回路設計については、Type-A USB 3.1 ハードウェア回路を参照してください。

<!-- en PDF p.13; unit 54 -->

![英語版テクニカルフィギュア・PDF p.13](/docs/rockchip-rk3588-usb/assets/en-p013-figure-01.webp)

<!-- en PDF p.13; unit 55 -->

図6 Type-A USB 3.1 インターフェイス

<!-- en PDF p.13; unit 56 -->

#### 2.2.2 タイプ-A USB 2.0 インターフェイス {#222-type-a-usb-20-interface}

<!-- en PDF p.13; unit 57 -->

RK3588は、タイプC0からタイプA USB 2.0 Type-C1にType-A USB 2.0 Type-C1にUSB 2.0 USB 2.0 HOST0 USB 2.0 HOST1まで、詳細なハードウェア回路設計については、Type-A USB 2.0ハードウェア回路を参照してください。

<!-- en PDF p.14; unit 58 -->

![英語版テクニカルフィギュア・PDF p.14](/docs/rockchip-rk3588-usb/assets/en-p014-figure-01.webp)

<!-- en PDF p.14; unit 59 -->

図7 Type-A USB 2.0 インターフェース

<!-- en PDF p.14; unit 60 -->

### 2.3 マイクロ インターフェイスのタイプ {#23-micro-interface-types}

<!-- en PDF p.14; unit 61 -->

#### 2.3.1 マイクロUSB 3.1インターフェイス {#231-micro-usb-31-interface}

<!-- en PDF p.14; unit 62 -->

RK3588 Type-C0/1は、マイクロUSB 3.1インターフェイスの設計をサポートできます。 しかし、マイクロUSB 3.1インターフェースで占める基板面積が大きいことを考えると、現在製品ではあまり使われません。 マイクロUSB 3.1とType-A USB 3.1のピンの違いは、主にID電圧レベルのハードウェア自動検出とOTG Device/HOSTモード間の切り替えに使用されるOTG IDピンの追加です。 OTG ID ピンは、RK3588 USB20_OTG_ID ピンに接続する必要があります。 内部的には、チップはIDのデフォルトプルアップを1.8Vの高電圧レベルに備えていますので、外部回路プルアップは不要です。

<!-- en PDF p.14; unit 63 -->

![英語版テクニカルフィギュア・PDF p.14](/docs/rockchip-rk3588-usb/assets/en-p014-figure-02.webp)

<!-- en PDF p.14; unit 64 -->

図8 マイクロUSB 3.1インターフェイス

<!-- en PDF p.14; unit 65 -->

#### 2.3.2 マイクロUSB 2.0インターフェイス {#232-micro-usb-20-interface}

<!-- en PDF p.14; unit 66 -->

RK3588 Type-C0はマイクロUSB 2.0のインターフェイス設計を支えることができます。 この設計アプローチの主な目的は、ハードウェア回路の設計を簡素化することですが、最大のUSB転送速度を削減します。

<!-- en PDF p.15; unit 67 -->

マイクロUSB 2.0とType-A USB 2.0のピンの違いは、主にOTG ID ピンの追加を含みます。これは、ID 電圧レベルの自動検出とOTG デバイス/HOST モード間の切り替えに使用されます。 OTG ID ピンは RK3588 USB20_OTG_ID ピンに接続する必要があります。 チップ内の1.8Vの高電圧レベルまで内部でIDを引いたため、回路内で外部のプルアップは必要ありません。

<!-- en PDF p.15; unit 68 -->

![英語版テクニカルフィギュア・PDF p.15](/docs/rockchip-rk3588-usb/assets/en-p015-figure-01.webp)

<!-- en PDF p.15; unit 69 -->

図9 マイクロUSB 2.0インターフェイス

<!-- en PDF p.15; unit 70 -->

## 3. . RK3588 USB Config 地図 {#3-rk3588-usb-config-map}

<!-- en PDF p.15; unit 71 -->

とりあえず RK3588 下記の図10にリストされている設定方法をサポートできる5つの独立したUSBコントローラーと7つの独立したUSB PHYsを特色にします。 Type-C0/1 は 4 つの構成を支えることができます: Config0: Type-C0 DP 機能 Config1 と: USB 2.0 OTG + DP 4 x レーン (スワップオフ) Config2: USB 2.0 OTG+ DP 4 x lane (スワップオン) Config3: USB 3.1 OTG + DP 2 x レーン (Swap オン) Config4: USB 3.1 ODT + DP 2 x 車線 (Swap オフ) USB 2.0 HOST0 /1 と USB3_HOST2 対応する設定: Config0: USB 2.0 HOST0 + USB 2.0 の HOST1 (USB3_HOST2 使用しない) Config1: USB 2.0 HOST0 + USB 2.0 の HOST1 コロンボと USB3_HOST2 Config2: USB 2.0 の HOST0 コロンボと USB3_HOST2 + USB 2.0 の HOST1

<!-- en PDF p.16; unit 72 -->

![英語版テクニカルフィギュア・PDF p.16](/docs/rockchip-rk3588-usb/assets/en-p016-figure-01.webp)

<!-- en PDF p.16; unit 73 -->

図10 RK3588 USB Config Map より詳細なUSB設定表については、SDK EVB参照回路図のUSBコントローラー構成表を参照してください。 DP コントローラーと USBDP PHY の 4 レーンは、適応のための USBDP PHY の DTS を変更することにより、図 11 で示すように任意のマッピングをサポートしていることに注意すべきです。 開発者がソフトウェアの適応方法を不明な場合は、ハードウェア回路設計用の図10にリストされている従来の構成を参照することをお勧めします。

<!-- en PDF p.16; unit 74 -->

![英語版テクニカルフィギュア・PDF p.16](/docs/rockchip-rk3588-usb/assets/en-p016-figure-02.webp)

<!-- en PDF p.16; unit 75 -->

図11 RK3588 DP車線マップ

<!-- en PDF p.16; unit 76 -->

## 4. . RK3588 USBハードウェア回路設計 {#4-rk3588-usb-hardware-circuit-design}

<!-- en PDF p.16; unit 77 -->

このセクションでは、主に様々なハードウェア回路設計ソリューションを概説しています。 RK3588 USBは実用的な適用で支えることができます。 図12に示すように、以下のインターフェースがサポートされています。 RK3588 以下は、 USB20 HOST0 <!-- の PDF p.17; ユニット 78 --> USB20 HOST1 USB30/DP1.4 MULTI0 USB30/DP1.4 MULTI1 USB30/PCIE2.0/SATA30 MULTI2 とりあえず RK3588S 欠乏する USB30/DP1.4 MULTI1 インターフェイス。

<!-- en PDF p.17; unit 79 -->

![英語版テクニカルフィギュア・PDF p.17](/docs/rockchip-rk3588-usb/assets/en-p017-figure-01.webp)

<!-- en PDF p.17; unit 80 -->

図12 RK3588 USBインターフェイスブロック図

<!-- en PDF p.17; unit 81 -->

### 4.1 USBのコントローラーの電源およびパワー消費量 {#41-usb-controller-power-supply-and-power-consumption}

<!-- en PDF p.17; unit 82 -->

経営管理

<!-- en PDF p.17; unit 83 -->

RK3588 USB コントローラーの電源は VDD_LOGIC です。 また、チップはUSBコントローラー専用の内部設計の電源ドメインで、下記の表7に示すように各USBコントローラーの対応するパワードメインを備えています。 表7:USBコントローラーとPDの対応

<!-- en PDF p.18; unit 84 -->

| USB のコントローラー | パワードメイン |
| --- | --- |
| USB 2.0 HOST0/1 の特長 | PD_USB |
| USB 3.1 OTG0/1 の特長 | PD_USB |
| USB 3.1 HOST2 | PD_PHP |

<!-- en PDF p.18; unit 85 -->

実用的なアプリケーションシナリオでは、LinuxのUSBコントローラードライバーは、USBインターフェイスの動作条件に基づいてUSBコントローラーのPDを動的に切り替え、Linux PMランタイム機構を使用してUSBコントローラーの消費電力を削減します。 最適な消費電力を達成するために、システムが2次レベルのスタンバイに入ると、ソフトウェアはUSBコントローラーのすべてのPDを強制的にシャットダウンします。 そのため、実際の製品アプリケーションシナリオでは、2番目のレベルのスタンバイ時にUSBコントローラーのレジスタの動作状態を維持する必要がある場合は、device_init_wakeupはUSBコントローラードライバーで呼び出される必要があります。これにより、USBコントローラーのPDが2番目のレベルのスタンバイ中にシャットダウンされるのを防ぐことができます。 USB コントローラーの消費電力制御戦略は以下の通りです。

<!-- en PDF p.18; unit 86 -->

1. 使用していないUSBコントローラーでは、対応するコントローラーDTSノードは無効に設定する必要があります。

<!-- en PDF p.18; unit 87 -->

2. カーネルが有効になっているUSBコントローラーでは、カーネルUSBドライバは既にUSBコントローラーのAuto Stopの機能をサポートしています(USB HOSTインターフェイスが外部デバイスに接続されていない場合、コントローラは自動的にサスペンションの低電力状態に入力します)。そのため、開発者はUSBコントローラーの動的電力管理をデバッグする必要はありません。 カーネル内のUSB 2.0 HOST0/1を無効にする方法は次のとおりです。

<!-- en PDF p.18; unit 88 -->

```text
# Disable USB 2.0 HOST0
&usb_host0_ehci {
        status = "disabled";
};

&usb_host0_ohci {
        status = "disabled";
};

# Disable USB 2.0 HOST1
&usb_host1_ehci {
        status = "disabled";
};

&usb_host1_ohci {
        status = "disabled";
};
```

<!-- en PDF p.19; unit 89 -->

### 4.2 USB PHYの電源およびパワー消費量管理 {#42-usb-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.19; unit 90 -->

#### 4.2.1 USB 2.0 PHY の電源およびパワー消費量管理 {#421-usb-20-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.19; unit 91 -->

RK3588は4つの独立したUSB 2.0 PHYsを支えます。 RK3588Sは、RK3588と比較して1つのUSB 2.0 PHY1を持っています。 内部的に、すべてのUSB 2.0 PHYはPD_BUS (生きている)に属し、すべてのUSB 2.0 PHYsは図13で示されている3つの電源ラインを共有します。 そのため、システム運用中では、ハードウェアの電源をOFFしPDを閉じるだけでUSB 2.0 PHYの消費電力を削減することはできません。

<!-- en PDF p.19; unit 92 -->

![英語版テクニカルフィギュア・PDF p.19](/docs/rockchip-rk3588-usb/assets/en-p019-figure-01.webp)

<!-- en PDF p.19; unit 93 -->

図13 USB 2.0 PHY電源 指定された最大値を超えたり、指定最小値の下にある場合、実際の回路ではUSB接続異常を引き起こす可能性があることを指摘すべきです。 表8 USB 2.0 PHYの電圧供給の条件

<!-- en PDF p.19; unit 94 -->

| 電源供給 | 最小限 | ノーマル | マックス | ユニット |
| --- | --- | --- | --- | --- |
| USB20_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| USB20_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| USB20_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |

<!-- en PDF p.19; unit 95 -->

USB 2.0 PHYのパワー消費量制御戦略は次のとおりです。

<!-- en PDF p.19; unit 96 -->

1. ファームウェアをダウンロードするマスロムUSBの機能をサポートするには、USB 2.0 PHYの電源が正常であることを確認する必要があります。

<!-- en PDF p.19; unit 97 -->

2. システムの電源がオンになったら、すべてのUSB 2.0 PHYはデフォルトでノーマルモードです。 ソフトウェアは、U-Boot SPLフェーズ(SDKは既にサポートされています)の低消費電力のIDDQモードでUSB 2.0 PHY1/PHY2/PHY3を構成します。 システムに入ると、カーネルUSBドライバは、アプリケーション要件に応じてIDDQモードを終了するために、対応するUSB 2.0 PHYを設定します。

<!-- en PDF p.19; unit 98 -->

3. 未使用の USB 2.0 PHY の場合、対応する USB 2.0 PHY DTS ノードは、無効化 (表 9 を参照) として構成する必要があります。

<!-- en PDF p.19; unit 99 -->

4. カーネルが有効になっているUSB 2.0 PHY では、カーネル USB 2.0 PHY ドライバーは PHY 上で動的電力消費制御を自動的に実行します。 デバイスが検出されると、<!--- en PDF p.20; ユニット100 - > USB 2.0 PHYをノーマルモードに設定します。 デバイスが検出されない場合、USB 2.0 PHYをサスペンドモードに自動的に設定します。異なる動作モードでUSB 2.0 PHYの消費電力データが表9に表示されます。 表9 USB 2.0 PHYのパワー消費量データ(単一USB 2.0 PHYのための統計学)

<!-- en PDF p.20; unit 101 -->

| 電源供給 | 読み書きデータ | ダイナミックスペンド | 無効な PHY | 第二レベルスタンバイ | ユニット |
| --- | --- | --- | --- | --- | --- |
| USB20_DVDD_0V75 | 7.1 | 2.6 | 0.05 | 0 | mA |
| USB20_AVDD_1V8 | 17.8 | 3.1 | 0.05 | 0 | mA |
| USB20_AVDD_3V3 | 3.3 | 0.05 | 0.05 | 0 | mA |

<!-- en PDF p.20; unit 102 -->

注: 読み書きのデータ電力消費のテストシナリオ: U2 ディスクでデータをコピーする PHY はノーマルモードです。動的サスペンションの出力のためのテストシナリオ: USB 2.0 PHY DTS が有効になっていますが、USB 周辺機器が接続されていない場合、 PHY は Suspend モードです。 PHY 無効電力消費のためのテストシナリオ: USB 2.0 PHY DTS は無効になっています。 PHY は IDDQ モードです。 2 レベルのスタンバイ電力消費のテストシナリオ: USB <!-- en PDF p.20 のすべての 3 つの電源ライン; 103 をユニット - > 2.0 PHY がオフになっています。表 10 接続 USB 2.0 PHY と USB コントローラー間の関係

<!-- en PDF p.20; unit 104 -->

| USB 2.0 の PHY | USB のコントローラー |
| --- | --- |
| USB 2.0 PHY0 | USB 3.1 OTG0 |
| USB 2.0 PHY1 | USB 3.1 OTG1 |
| USB 2.0 PHY2 | USB 2.0 HOST0 |
| USB 2.0 PHY3 | USB 2.0 HOST1 |

<!-- en PDF p.20; unit 105 -->

カーネル内のUSB 2.0 PHY2/3を無効にする方法は次のとおりです。

<!-- en PDF p.20; unit 106 -->

```text
&u2phy2 {
        status = "disabled";
};

&u2phy3 {
        status = "disabled";
};

&u2phy2_host {
        status = "disabled";
};

&u2phy3_host {
        status = "disabled";
};
```

<!-- en PDF p.21; unit 108 -->

#### 4.2.2 USB 3.1 PHY の電源およびパワー消費量管理 {#422-usb-31-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.21; unit 109 -->

RK3588はUSB 3.1のコンボのPHYsの2つのタイプを支えます:

<!-- en PDF p.21; unit 110 -->

1. USB 3.1/DPのコンボPHY

<!-- en PDF p.21; unit 111 -->

2. USB 3.1/SATA/PCIeのコンボPHYテーブル11の関係の関係の関係USB 3.1のコンボPHYおよびUSBのコントローラー間の関係

<!-- en PDF p.21; unit 112 -->

| USB 3.1 コンボPHY | USB のコントローラー |
| --- | --- |
| USB 3.1/DPのコンボPHY0 | USB 3.1 OTG0 |
| USB 3.1/DPのコンボPHY1 | USB 3.1 OTG1 |
| USB 3.1/SATA/PCIeのコンボPHY2 | USB 3.1 HOST2 |

<!-- en PDF p.21; unit 113 -->

USB 3.1コンボPHYの2種類が異なるため、電源と消費電力制御方式は異なります。

<!-- en PDF p.21; unit 114 -->

##### 4.2.2.1 USB 3.1/DP のコンボ PHY {#4221-usb-31dp-combo-phy}

<!-- en PDF p.21; unit 115 -->

RK3588は2つの独立したUSB 3.1/DPのコンボPHYsを支えます。 RK3588SはRK3588と比較される1つのより少しUSB 3.1/DPのコンボPHY1を持っています。 内部的に、USB 3.1/DP のコンボ PHYs は PD_BUS (生きている) に、および外面的に、各 PHY に図 14 で示すように自身の独立した電源ピンがあります。

<!-- en PDF p.22; unit 116 -->

![英語版テクニカルフィギュア・PDF p.22](/docs/rockchip-rk3588-usb/assets/en-p022-figure-01.webp)

<!-- en PDF p.22; unit 117 -->

図14 RK3588 USB 3.1/DPのコンボのPHYの電源テーブル12 USB 3.1/DPのコンボのPHYの電圧条件

<!-- en PDF p.22; unit 118 -->

| 電源供給 | 最小限 | ノミナル | マックス | ユニット |
| --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |

<!-- en PDF p.22; unit 119 -->

USB 3.1/DPのコンボPHYのパワー消費量制御の作戦は次としてあります:

<!-- en PDF p.22; unit 120 -->

1. マスロムUSBファームウェアのダウンロード機能をサポートするには、Type-C0 USBDP PHY0の電源が正常であることを確認する必要があります。

<!-- en PDF p.22; unit 121 -->

2. Type-C1 インターフェイスが使用されていない場合、対応する Type-C1 USBDP PHY1 は電源遮断できます。

<!-- en PDF p.22; unit 122 -->

3. システムを動力を与えられた後、初期化状態のUSBDP PHYの消費電力は最も低いです。

<!-- en PDF p.22; unit 123 -->

4. 未使用の USBDP PHY の場合、対応する USBDP PHY DTS ノードは無効に設定され、つまり、最小電力消費で PHY を初期化状態に保つ必要があります。

<!-- en PDF p.22; unit 124 -->

5. カーネルが有効になっているUSBDP PHYの場合、カーネルUSBDP PHYドライバーはPHY上で動的電力消費制御を自動的に実行します。 デバイスが検出されると、USBDP PHYをP0状態に自動的に設定します。 デバイスが検出されないとき、自動的にUSBDP PHYをP3状態(タイプAインターフェイスのために)またはリセット状態(タイプCインターフェイス用)にセットします。テーブル13 USB 3.1/DPコンボPHYパワー消費データ

<!-- en PDF p.23; unit 125 -->

(単一USB 3.1/DPのコンボPHYのパワー消費量のための統計学)

<!-- en PDF p.23; unit 126 -->

| 電源供給 | 読み書きデータ | ダイナミックスリープ[1] | ダイナミックスリープ[2] | 無効な PHY | 深いスタンバイ | ユニット |
| --- | --- | --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 115.7 | 6.8 | 7.9 | 2 | 0 | mA |
| VDDH_1V8 | 29.4 | 0 | 2 | 0 | 0 | mA |

<!-- en PDF p.23; unit 127 -->

Note: 読み書きデータのための消費電力テストシナリオ: U3ディスクからデータをコピーする PHY は P0 状態にあります。 動的睡眠力[1]のためのパワー消費量テストシナリオ: タイプCインターフェイス、接続される USB の周辺機器なし、 PHY はリセット状態にあります。 ダイナミックスリープパワー[2]: Type-A インターフェイス、接続されていない USB は P3 状態にあります。 PHY の消費電力テストシナリオ: PHY の DTS ノードは無効に構成され、PHY は最も低い電力消費で初期化されていない状態にあります。 パワー消費量テスト シナリオは、ディープスタンバイ: PHY の電源がオフになっています。 カーネル内の USBDP PHY1 を無効にする方法は次のとおりです。

<!-- en PDF p.23; unit 128 -->

```text
&usbdp_phy1 {
        status = "disabled";
};

&usbdp_phy1_dp {
        status = "disabled";
};

&usbdp_phy1_u3 {
        status = "disabled";
};
```

<!-- en PDF p.23; unit 129 -->

##### 4.2.2.2 USB 3.1/SATA/PCIeのコンボPHY {#4222-usb-31satapcie-combo-phy}

<!-- en PDF p.23; unit 130 -->

RK3588は1 USB3.1/SATA/PCIeのコンボPHYを支えます。 内部的にチップ内で、このPHYはPD_BUS(Alive)に属し、外部的には図15に示すように、PHYには独立した電源があります。

<!-- en PDF p.24; unit 131 -->

![英語版テクニカルフィギュア・PDF p.24](/docs/rockchip-rk3588-usb/assets/en-p024-figure-01.webp)

<!-- en PDF p.24; unit 132 -->

図15 RK3588 USB 3.1/SATA/PCIeのコンボのPHYの電源テーブル14 USB 3.1/SATA/PCIeのコンボのフィリップス電圧の条件

<!-- en PDF p.24; unit 133 -->

| 電源供給 | 最小限 | ノーマル | マックス | ユニット |
| --- | --- | --- | --- | --- |
| AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |

<!-- en PDF p.24; unit 134 -->

USB 3.1/SATA/PCIeのコンボPHYのパワー消費量制御の作戦は次としてあります:

<!-- en PDF p.24; unit 135 -->

1. チップが電源を入れた場合、動作状態にUSB 3.1/SATA/PCIe Combo PHYのデフォルト値。 ソフトウェアは、U-Boot SPLフェーズの初期状態にある PHY を構成し、PHY の最低消費電力を維持します。 カーネルを入力した後、USB コントローラードライバーは、rockchip_combphy_init() 関数を呼び出すことで PHY のリセットを解放します。

<!-- en PDF p.24; unit 136 -->

2. PHYの動的電力消費制御:コンボPHYがUSBモードで作動するとき、PIPEの状態(P0/P1/P2/P3)は、USBコントローラーハードウェアによって自動的に制御され、動的に異なる作業シナリオに従ってP0/P1/P2/P3状態に入り、出ます。 例えば、USB デバイスが入らないと、PIPE は P3 状態にある。 U3 ディスクが差し込まれると、P0 状態に切り替えます。U3 HUB が接続されると、HUB の下流ポートが他の USB 周辺機器に接続されていない限り、PIPE の状態は自動的に P3 状態の低電力を入力します。 USB周辺機器がU3 HUBに差し込まれると、PIPE状態がP0に自動的に切り替えられます。(注:P0は通常の動作状態です。P3は最も低い電力状態です)

<!-- en PDF p.24; unit 137 -->

3. USB 3.1 HOST2 インターフェイスが使用されていないことを明らかなとき、対応する USB 3.1/SATA/PCIe のコンボ PHY は非電力化することができます。

<!-- en PDF p.24; unit 138 -->

4. PHY が動力を与えられた場合、この PHY が使用されていない場合は、対応する PHY DTS ノードは無効化するように構成する必要があります。つまり、PHY を最低消費電力でリセット状態に保つことを意味します。表 15 USB 3.1/SATA/PCIe のコンボ PHY 消費電力データ

<!-- en PDF p.24; unit 139 -->

| 電源供給 | 読み書きデータ | ダイナミックな睡眠 | 無効な PHY | 第二レベルスタンバイ | ユニット |
| --- | --- | --- | --- | --- | --- |
| AVDD_0V85 | 43.4 | 43.3 | 0.4 | 0 | mA |
| AVDD_1V8 | 4.3 | 4.1 | 0.2 | 0 | mA |

<!-- en PDF p.25; unit 140 -->

Note: データの読み込み/書き込みのシナリオ: U3 ディスクを接続して、 P0 の状態で PHY をコピーします。 動的眠りのためのテストシナリオ: PHY DTS が有効になっていますが、P3 状態の PHY と接続されていない USB 周辺機器は接続されていません。 PHY のテストシナリオ: PHY の DTS ノードは、リセット状態で PHY が無効に構成されます。 2 レベルのスタンバイ電力消費のテストシナリオ: PHY の両電源がオフになります。 カーネル内の USB 3.1/SATA/PCIe のコンボ PHY を無効にする方法は、次のようにします。

<!-- en PDF p.25; unit 141 -->

```text
&combphy2_psu {
        status = "disabled";
};
```

<!-- en PDF p.25; unit 142 -->

### 4.3 USBハードウェア回路設計 {#43-usb-hardware-circuit-design}

<!-- en PDF p.25; unit 143 -->

#### 4.3.1 TYPEC0_USB20_VBUSDETの回路設計 {#431-typec0_usb20_vbusdet-circuit-design}

<!-- en PDF p.25; unit 144 -->

TYPEC0_USB20_VBUSDETはUSBデバイスシナリオに使用され、USBデバイスの接続と接続を検知します。 TYPEC0_USB20_VBUSDETの設計検討は次のとおりです: Type-C0がタイプCインターフェイスとしてPDの機能を支えるように設計されているとき、すなわち外的なタイプCのコントローラーの破片(のような:FUSB302かHUSB311)を支えます、 RK3588 EVB1のタイプC0 (TYPEC0_USB20_VBUSDETは固定的にVCC_3V3_S0まで引っ張られます)、ソフトウェア ドライバーはタイプCのコントローラーの破片のCCによってUSB装置の接続そして切断を検出できます;他の回路設計機構のために外的なタイプCのコントローラーの破片を(タイプC0 USB 2.0だけのようなタイプC0 USB 2.0、タイプA USB 3.1、 マイクロUSB 2.0/3.1)、TYPEC0_USB20_VBUSDETは従来の電圧分割回路設計を、USBインターフェイスのVBUSピンに接続し、VBUSDETは一定の電源として設計されていない(USB HOSTの必要性があれば、独立したGPIOまたはPMIC VBUS制御は、他のUSB HOSTインターフェイスと共有されていない要求されます)。 チップ入力エンドTYPEC0_USB20_VBUSDETの高レベル範囲が[0.9V〜3.3V]である必要があります。

<!-- en PDF p.25; unit 145 -->

#### 4.3.2 マスクローム USB 回路設計 {#432-maskrom-usb-circuit-design}

<!-- en PDF p.25; unit 146 -->

RK3588のSmomromはファームウェアのダウンロードの機能のためにタイプC0 USB 2.0を一貫して利用します。 関連する回路設計は、以下の図16に示します。 マスロムUSBのダウンロード機能の正常な動作を確保するために、次の要件を満たす必要があります: TYPEC0_USB20_VBUSDETは外部のプルアップをサポートし、フローティングを残さない必要があります。 タイプC0 USBDP PHY(TYPEC0_DP0_VDD_0V85/TYPEC0_DP0_VDDA_0V85/TYPEC0_DP0_VDDH_1V8)および外部参照<!--- en PDF p.26; ユニット147 -->抵抗器(TYPEC0_DP0_REXT)は、適切に接続する必要があります。 システムを入ると、TypeC0 USBDP PHY 上で低電力処理が行われます。

<!-- en PDF p.26; unit 148 -->

![英語版テクニカルフィギュア・PDF p.26](/docs/rockchip-rk3588-usb/assets/en-p026-figure-01.webp)

<!-- en PDF p.26; unit 149 -->

図16 RK3588のSmomrom USB2のファームウェアのダウンロードの港の回路

<!-- en PDF p.26; unit 150 -->

#### 4.3.3 タイプC USB 3.1/DP のフル機能ハードウェア回路 {#433-type-c-usb-31dp-full-function-hardware-circuit}

<!-- en PDF p.26; unit 151 -->

このソリューションは、RK3588 Type-C0 および Type-C1 に適用されます。 RK3588 EVB1 Type-C0のハードウェア回路設計を例に挙げます。

<!-- en PDF p.26; unit 152 -->

1. RK3588 Type-C0とType-Cインタフェースの各ピン間の詳細な接続関係については、タイプC USB 3.1/DPフル機能インターフェイスの表5を参照してください。

<!-- en PDF p.26; unit 153 -->

2. Type-C回路は、外部タイプCコントローラチップで、Type-C(両側の検出、高電圧、高電流PDプロトコルの相互作用など)の全機能を実現しています。 RK3588は、一般的に使用されるタイプCコントローラチップをサポートすることができます。詳細は、タイプCコントローラチップサポートリストを参照してください。

<!-- en PDF p.26; unit 154 -->

3. 高圧充電機能をサポートし、ハードウェア回路のリスクを削減するために、TYPEC0_USB20_VBUSDETは、タイプCインターフェイスのVBUSに接続されてはならない、<!-- en PDF p.26への固定プルアップ;ユニット155 - > 3.3Vは十分です(図17 TYPEC0_USB20_VBUSDETにVCC_3V3_S0)に接続されているが、フローティングを解除する必要はありません。

<!-- en PDF p.26; unit 156 -->

4. TYPEC0_USB20_OTG_IDは、マイクロインタフェースタイプのOTG機能にのみ使用されており、Type-C回路では必要ではありません。フローティングを放ちます。

<!-- en PDF p.26; unit 157 -->

5. TYPEC0_SBU1/TYPEC0_SBU2 は、DP 代替モードの AUX 通信にのみ使用されます。 <!-- en PDF p.27 によると、 158 - > AUX プロトコルの要件をユニット化し、SBU1/SBU2 は、Type-C インターフェイスの前面と背面のインサートに基づいて、対応する電圧レベルまで引き上げるべきです。 RK3588チップは内部でSBU1/SBU2の自動プルアップを実施しないため、ハードウェア回路(図19のTYPEC0_SBU1_DC/TYPEC0_SBU2_DCに相当する)で外部に2つのGPIO制御を追加する必要があります。 GPIOのデフォルトのプルアップとプルダウン方法には、GPIOの任意のGPIOが選択できません。 ソフトウェアでは、適応のためのusbdp_phyノードのプロパティsbu1-dc-gpiosとsbu2-dc-gpiosを変更する必要があります。

<!-- en PDF p.27; unit 159 -->

6. Type-C USB DTS のソフトウェア構成については、Type-C USB 3.1/DP のフル機能 DTS の構成を参照してください。

<!-- en PDF p.27; unit 160 -->

![英語版テクニカルフィギュア・PDF p.27](/docs/rockchip-rk3588-usb/assets/en-p027-figure-01.webp)

<!-- en PDF p.27; unit 161 -->

図17 RK3588タイプC0回路

<!-- en PDF p.27; unit 162 -->

![英語版テクニカルフィギュア・PDF p.27](/docs/rockchip-rk3588-usb/assets/en-p027-figure-02.webp)

<!-- en PDF p.27; unit 163 -->

図18 RK3588タイプC0 PDコントローラー回路とVBUS制御回路

<!-- en PDF p.28; unit 164 -->

![英語版テクニカルフィギュア・PDF p.28](/docs/rockchip-rk3588-usb/assets/en-p028-figure-01.webp)

<!-- en PDF p.28; unit 165 -->

図19 RK3588タイプC0インターフェイス

<!-- en PDF p.28; unit 166 -->

#### 4.3.4 Type-C to Type-A USB 3.1/DP ハードウェア回路 {#434-type-c-to-type-a-usb-31dp-hardware-circuit}

<!-- en PDF p.28; unit 167 -->

このソリューションは、RK3588 Type-C0 と Type-C1 に適用され、独立した Type-A USB 3.1 インターフェイスと DP (2 x Lane) インターフェースに分割できます。 RK3588 EVB2 Type-C0 を Type-A USB 3.1/DP ハードウェア回路設計に例として取り込む。

<!-- en PDF p.28; unit 168 -->

1. Type-A USB 3.1 は TYPEC0_SSRX1P/N および TYPEC0_SSTX1P/N (破片の内部 USBDP PHY の lane0/1 に相当します)、DP が DP0_TX2P/N および DP0_TX3P/N (破片の内部 USBDP PHY の lane2/3 にcorresponding ) を使用する間、使用しました;

<!-- en PDF p.28; unit 169 -->

2. USB OTG に Device/HOST アプリケーション用のシナリオがある場合、30KΩ抵抗による Type-A USB インターフェイスの VBUS に接続される TYPEC0_OTG_VBUSDET をお勧めします。

<!-- en PDF p.28; unit 170 -->

3. Type-A VBUS(VCC5V0_USB30_HOST2)の電源はGPIOで制御され、OTGがデバイスモードの場合VBUS出力をオフにします。 OTG が HOST モードの場合、VBUS 出力がオンになります。 また、電圧調整装置のチップSY6280AACの出力電流は、下図21に示すように、最大電流Ilim(A)=6800/Rset(ohm)で、OCBピンに接続された抵抗器によって決定され、VBUS出力電流制限は1Aです。

<!-- en PDF p.28; unit 171 -->

4. Type-C の対応する DTS の設定は Type-A USB 3.1/DP へ行ってください。Type-C は Type-A USB 3.1/DP DTS の構成に参照してください。 注: 理論では、ハードウェア回路は、Type-A USB 3.1 および lane0/1 用の lane2/3 を DP で使用するように設計することもできますが、ソフトウェアは、usbdp_phy ノードの属性ロックチップ、dp-lane-mux をハードウェア設計に適応させる必要があります。

<!-- en PDF p.29; unit 172 -->

![英語版テクニカルフィギュア・PDF p.29](/docs/rockchip-rk3588-usb/assets/en-p029-figure-01.webp)

<!-- en PDF p.29; unit 173 -->

図20 RK3588タイプ-A USB 3.1/DP回路

<!-- en PDF p.29; unit 174 -->

![英語版テクニカルフィギュア・PDF p.29](/docs/rockchip-rk3588-usb/assets/en-p029-figure-02.webp)

<!-- en PDF p.29; unit 175 -->

図21 RK3588タイプ-A USB3.1/DPインターフェイス

<!-- en PDF p.30; unit 176 -->

#### 4.3.5 タイプ-CへのタイプA USB 2.0/DPハードウェア回路 {#435-type-c-to-type-a-usb-20dp-hardware-circuit}

<!-- en PDF p.30; unit 177 -->

このソリューションは、独立したタイプ A USB 2.0 インターフェイスと DP (4 x Lane) インターフェースに分離できる RK3588 Type-C0 および Type-C1 に適用されます。 RK3588 NVRのデモ ボードのタイプC1をタイプA USB 2.0/DPのハードウェア回路の設計に例として取って下さい。

<!-- en PDF p.30; unit 178 -->

1. TYPEC1 USBDP PHYの4 xレーンはDPインターフェイスのために十分に利用され、USBはUSBDP PHYを使用しません;

<!-- en PDF p.30; unit 179 -->

2. TYPEC1 USBがHOSTモードにのみ使用される場合、TYPEC1_USB20_OTG_IDとTYPEC1_USB20_VBUSDETはフローティングを左にすることができます。

<!-- en PDF p.30; unit 180 -->

3. Type-A VBUS(VCC5V0_USB20_HOST)の電源はGPIOで制御され、OTGがHOSTモードの場合、VBUS出力がオンになります。 また、電圧調整装置のチップSY6280AACの出力電流は、下図23に示すように、最大電流Ilim(A)=6800/Rset(オーム)で、OCBピンに接続された抵抗器によって決定され、VBUS出力電流制限は1.45Aです。

<!-- en PDF p.30; unit 181 -->

4. Type-C の対応する DTS の設定は Type-A USB 2.0/DP に、Type-C を参照して下さい。

<!-- en PDF p.30; unit 182 -->

![英語版のテクニカルフィギュア・PDF p.30](/docs/rockchip-rk3588-usb/assets/en-p030-figure-01.webp)

<!-- en PDF p.30; unit 183 -->

図22 RK3588タイプ-A USB 2.0/DP回路

<!-- en PDF p.31; unit 184 -->

![英語版テクニカルフィギュア・PDF p.31](/docs/rockchip-rk3588-usb/assets/en-p031-figure-01.webp)

<!-- en PDF p.31; unit 185 -->

図23 RK3588タイプ-A USB2/DPをHDMIインターフェイスに

<!-- en PDF p.31; unit 186 -->

#### 4.3.6 タイプ-A USB 3.1ハードウェア回路 {#436-type-a-usb-31-hardware-circuit}

<!-- en PDF p.31; unit 187 -->

このソリューションは、RK3588 Type-C0、Type-C1、USB 3.1 HOST2 に適用可能です。 Type-C0/C1 の Type-A USB 3.1 に対応したハードウェア回路設計については、Type-A USB 3.1/DP ハードウェア回路の USB 3.1 回路設計セクションを参照してください。 このセクションでは、USB 3.1 HOST2に対応したType-A USB 3.1のハードウェア回路設計に焦点を当てています。 この開発ガイドの前のセクションでは、RK3588 USBコントローラーとPHYへの導入、USB 3.1 HOST_2(別名USB30_2)のコントローラーはUSB 2.0 PHYを付属しません、従ってUSB 3.1 HOST_2は完全なUSB 3.1インターフェイス機能を形作るためにUSB 2.0 HOST0/1と結合される必要があります。 RK3588 EVB2 USB30_2のHOSTハードウェア回路の設計を例にとらえて下さい。

<!-- en PDF p.31; unit 188 -->

1. USB 3.1 HOST2はUSB 2.0 HOST1と完全なUSB 3.1インターフェイスを形作ります;

<!-- en PDF p.31; unit 189 -->

2. RK3588の破片の設計に従って、USB 3.1 HOST2はまたタイプC0/1のUSB 2.0と結合することができますが、Type-C0/C1がUSB装置としてまた使用されるかもしれないことを考えると、USB 3.1 OTGのコントローラーの装置そしてホスト機能が同時に使用できません[2]、従ってソフトウェアおよびハードウェアの設計を簡素化するために、 USB 3.1 HOST2 は、USB <!-- en PDF p.31 とのみ組み合わせることが推奨されます。ユニット 190 --> 2.0 HOST0/1;

<!-- en PDF p.31; unit 191 -->

3. Type-A USB 3.1に対応したDTS設定は、Type-A USB 3.1 DTSの設定を参照してください。

<!-- en PDF p.32; unit 192 -->

![英語版テクニカルフィギュア・PDF p.32](/docs/rockchip-rk3588-usb/assets/en-p032-figure-01.webp)

<!-- en PDF p.32; unit 193 -->

図24 RK3588 USB 3.1 HOST2回路

<!-- en PDF p.32; unit 194 -->

![英語版テクニカルフィギュア・PDF p.32](/docs/rockchip-rk3588-usb/assets/en-p032-figure-02.webp)

<!-- en PDF p.32; unit 195 -->

図25 RK3588 USB 3.1 HOST2インターフェイス

<!-- en PDF p.32; unit 196 -->

#### 4.3.7 タイプ-A USB 2.0ハードウェア回路 {#437-type-a-usb-20-hardware-circuit}

<!-- en PDF p.32; unit 197 -->

このソリューションは、RK3588 USB 2.0 HOST0/1 に適用可能です。 RK3588 EVB1 USB 2.0 HOST0/1 のハードウェア回路設計を例にとらえ。

<!-- en PDF p.32; unit 198 -->

1. USB 2.0 HOST0/1はVBUSの電源(VCC5V0_USB20_HOST)を共有し、VBUSの電圧調整装置の破片SY6280AACの出力を調整します。 出力電流の最大値は、電圧調整器のチップのOCBピンに接続された抵抗器によって決定されます。最大電流のIlim(A)=6800 / Rset(オーム)、図26で示すように、VBUS出力電流制限は1.45Aです。

<!-- en PDF p.32; unit 199 -->

2. Type-A USB 2.0に対応したDTS設定については、Type-A USB 2.0 DTSの設定を参照してください。

<!-- en PDF p.33; unit 200 -->

![英語版テクニカルフィギュア・PDF p.33](/docs/rockchip-rk3588-usb/assets/en-p033-figure-01.webp)

<!-- en PDF p.33; unit 201 -->

図26 RK3588タイプ-A USB 2.0のHOST回路

<!-- en PDF p.33; unit 202 -->

## 5. .. RK3588 USB DTSの設定 {#5-rk3588-usb-dts-configuration}

<!-- en PDF p.33; unit 203 -->

RK3588 USB DTS 構成は下記のものを含んでいます: 破片レベルの USB のコントローラー/PHY DTSI 構成および板レベル DTS 構成。 詳細な設定方法は、カーネルのドキュメントを参照してください。

<!-- en PDF p.33; unit 204 -->

1. カーネル/ドキュメント/デビストツリー/バインド/usb/snps、dwc3.yaml

<!-- en PDF p.33; unit 205 -->

2. カーネル/ドキュメント/デビストツリー/バインド/usb/generic-ohci.yaml

<!-- en PDF p.33; unit 206 -->

3. カーネル/ドキュメント/デビストツリー/バインド/usb/generic-ehci.yaml

<!-- en PDF p.33; unit 207 -->

4. カーネル/ドキュメント/デバイスツリー/バインド/コネクタ/usb-connector.yaml

<!-- en PDF p.33; unit 208 -->

5. カーネル/ドキュメント/デビストツリー/バインド/フィ/フィ・ロックチップインノusb2.yaml

<!-- en PDF p.33; unit 209 -->

6. カーネル/ドキュメント/デビストツリー/バインド/フィ/フィ・ロックチップ-usbdp.yaml

<!-- en PDF p.33; unit 210 -->

7. kernel/Documentation/devicetree/bindings/phy/phy/phy-rockchip-naneng-combphy.txt

<!-- en PDF p.33; unit 211 -->

### 5.1 USBの破片レベルDTSI構成 {#51-usb-chip-level-dtsi-configuration}

<!-- en PDF p.33; unit 212 -->

RK3588 DTSIファイル内のUSBコントローラーとPHYに関するメインノードは、以下に示します。 USB DTSI ノード構成は、USB コントローラーと PHY の共通リソースと属性に関係しているため、開発者が変更を行わないことを推奨します。

<!-- en PDF p.34; unit 213 -->

USB 3.1 OTG0、USB 2.0 HOST0/1、USB 3.1 HOST2 用の DTSI 構成は rk3588s- evb.dtsi に設置されています。 USB 3.1 OTG1 の DTSI 構成は rk3588-evb.dts にあります。 対応する完全なDTSIパスは次のとおりです。 arch/arm64/boot/dts/rockchip/rk3588s.dtsi arch/arm64/boot/dts/rockchip/rk3588.dtsi ノート: RK3588/RK3588SのすべてのUSBのコントローラーおよびPHYsはrk3588s-evb.dtsiおよびrk3588-evb.dtsiのステータス=「okay」として構成されます。 製品のボードレベルの DTS ファイルがこれら 2 つの EVB DTSI ファイルを含む場合、ボードレベルの DTS ファイル内の「無効」として未使用の USB ノードを構成するのみが必要です。 USBインターフェースとUSB DTSノード間の通信は、以下の16表に示されています。 表16 RK3588 USBインターフェイスとUSB DTSノード間の対応

<!-- en PDF p.34; unit 214 -->

| USBインターフェイス名(回路図) | USB のコントローラー DTS ノード | USB PHY DTS ノード |
| --- | --- | --- |
| TYPEC0 | usbdrd3_0 usbdrd_dwc3_0 | u2phy0 u2phy0_otg usbdp_phy0 usbdp_phy0_u3 |
| TYPEC1 | usbdrd3_1 usbdrd_dwc3_1 | u2phy1 u2phy1_otg usbdp_phy1 usbdp_phy1_u3 |
| USB20_HOST0 | usb_host0_ehci usb_host0_ohci | u2phy2 u2phy2_host |
| USB20_HOST1 | usb_host1_ehci usb_host1_ohci | u2phy3 u2phy3_host |
| USB30_2 | usbhost3_0 usbhost_dwc3_0 | combphy2_psu |

<!-- en PDF p.34; unit 215 -->

USB のコントローラー DTSI ノードは次としてあります:

<!-- en PDF p.34; unit 216 -->

```text
#USB3.1 OTG0 Controller
usbdrd3_0: usbdrd3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_0: usb@fc000000 {
                compatible = "snps,dwc3";
                ......
        };
};
#USB2.0 HOST0 Controller
usb_host0_ehci: usb@fc800000 {
        compatible = "generic-ehci";
        ......
};

usb_host0_ohci: usb@fc840000 {
        compatible = "generic-ohci";
        ......
};

#USB2.0 HOST1 Controller
usb_host1_ehci: usb@fc880000 {
        compatible = "generic-ehci";
        ......
};

usb_host1_ohci: usb@fc8c0000 {
        compatible = "generic-ohci";
        ......
};

#USB3.1 HOST2 Controller
usbhost3_0: usbhost3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbhost_dwc3_0: usb@fcd00000 {
                compatible = "snps,dwc3";
                ......
        };
};

#USB3.1 OTG1 Controller
usbdrd3_1: usbdrd3_1 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_1: usb@fc400000 {
                compatible = "snps,dwc3";
                ......
        };
};
```

<!-- en PDF p.35; unit 218 -->

USB PHY DTSIノードは、次のようにします。注記:USB PHYとUSBコントローラーは、1対1の対応を持ち、ペアで設定する必要があります。 USB PHYとコントローラー間の接続関係は、チップの内側にあるRK3588 USBコントローラーとPHY導入図1と表16を参照してください。 DTSI ノードでは、対応する USB PHY は、USB コントローラーノードの「phys」属性を介して関連付けられています。

<!-- en PDF p.35; unit 219 -->

```text
#USB2.0 PHY0
usb2phy0_grf: syscon@fd5d0000 {
                compatible = "rockchip,rk3588-usb2phy-grf", "syscon",
                             "simple-mfd";
                ......
                u2phy0: usb2-phy@0 {
                        compatible = "rockchip,rk3588-usb2phy";
                        ......
                        u2phy0_otg: otg-port {
                                #phy-cells = <0>;
                                status = "disabled";
                        };
                };
        };

#USB2.0 PHY1
usb2phy1_grf: syscon@fd5d4000 {
    ......
};

#USB2.0 PHY2
usb2phy2_grf: syscon@fd5d8000 {
    ......
};

#USB2.0 PHY3
usb2phy3_grf: syscon@fd5dc000 {
    ......
};

#USB3.1/DP Combo PHY0
usbdp_phy0: phy@fed80000 {
        compatible = "rockchip,rk3588-usbdp-phy";
        ......
        usbdp_phy0_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        usbdp_phy0_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/DP Combo PHY1
usbdp_phy1: phy@fed90000 {
    ......
};

#USB3.1/SATA/PCIe PHY2
combphy2_psu: phy@fee20000 {
        compatible = "rockchip,rk3588-naneng-combphy";
        ......
};
```

<!-- en PDF p.37; unit 221 -->

### 5.2 Type-C USB 3.1/DP のフル機能 DTS 構成 {#52-type-c-usb-31dp-full-function-dts-configuration}

<!-- en PDF p.37; unit 222 -->

arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi の Type-C0 インターフェイスの DTS 構成を参照して下さい。

<!-- en PDF p.37; unit 223 -->

```text
#USB2.0 PHY configuration attribute "rockchip,typec-vbus-det", indicating support for
hardware design where Type-C VBUS_DET is always pulled high
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

#USB3.1/DP PHY0, configure properties "sbu1-dc-gpios" and "sbu2-dc-gpios" according to
hardware design
&usbdp_phy0 {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy0_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

#USB3.1 OTG0 Controller
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#VBUS GPIO configuration, controlled by the Type-C controller chip driver
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PD0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&typec5v_pwren>;
};

#Configure external Type-C controller chip FUSB302
#Configure properties "I2C/interrupts/vbus-supply/usb_con" according to actual hardware
design
&i2c2 {
        status = "okay";
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio3>;
                interrupts = <RK_PB4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;

                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;
                        sink-pdos =
                                <PDO_FIXED(5000, 1000, PDO_FIXED_USB_COMM)>;
                        source-pdos =
                                <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;

                        altmodes {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                altmode@0 {
                                        reg = <0>;
                                        svid = <0xff01>;
                                        vdo = <0xffffffff>;
                                };
                        };

                        ports {
                            ......
                        };
                };
        };
};
```

<!-- en PDF p.39; unit 226 -->

注: HUSB311 チップを FUSB302 チップに交換する場合は、FUSB302 に基づいて DTS の設定を変更し、変更を参照してください。

<!-- en PDF p.39; unit 227 -->

```text
#Configure external Type-C controller chip HUSB311
&i2c2 {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

<!-- en PDF p.39; unit 228 -->

### 5.3 Type-C から Type-A への USB 3.1/DP DTS の構成 {#53-usb-31dp-dts-configuration-for-type-c-to-type-a}

<!-- en PDF p.39; unit 229 -->

Type-C0 の DTS 設定は、Type-A USB 3.1/DP の arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi を参照して下さい。

<!-- en PDF p.39; unit 230 -->

```text
#Configure the "phy-supply" property for USB2.0 PHY0 to control the 5V VBUS output
#Note: Using phy-supply does not allow for dynamic switching of VBUS. If the OTG exclusively
uses a GPIO and does not share it with other HOSTs, and if OTG needs to support both
Device/HOST, it should be configured as "vbus-supply = <&vcc5v0_otg>" to achieve dynamic
VBUS switching.
&u2phy0_otg {
        phy-supply = <&vcc5v0_host>;
};

#Configure the VBUS GPIO, which is controlled by the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB3.1/DP PHY0, only need to configure DP to use lane2/3, the driver will automatically
allocate lane0/1 for USB3.1 Rx/Tx
#If the hardware design uses DP on lane0/1, this should be configured as "rockchip,dp-lane-
mux = <0 1>"
#Note: In actual circuitry, even if DP is not supported, "rockchip,dp-lane-mux" must be
configured, otherwise the USBDP PHY driver cannot automatically allocate lanes to USB3.1
&usbdp_phy0 {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#Set "dr_mode" to "otg" and configure the "extcon" property to support software switching
between Device/Host modes
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

<!-- en PDF p.40; unit 232 -->

### 5.4 USB 2.0/DP DTS の Type-C のための構成はタイプ A にタイプします {#54-usb-20dp-dts-configuration-for-type-c-to-type-a}

<!-- en PDF p.40; unit 233 -->

Type-C1 の DTS 構成を Type-A USB 2.0/DP に arch/arm64/boot/dts/rockchip/rk3588-nvr-demo.dtsi を参照して下さい。

<!-- en PDF p.40; unit 234 -->

```text
#Configure the "phy-supply" property for USB2.0 PHY1 to control the 5V VBUS output
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};

#Configure the VBUS GPIO, controlled by the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host-regulator {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_sys>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};
#USB3.1/DP PHY1, configure DP to use lanes 0/1/2/3
#Adjust the "rockchip,dp-lane-mux" property according to the actual hardware design
#Set the "maximum-speed" property to inform the USBDP driver to limit USB to USB2.0 only
&usbdp_phy1 {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy1_dp {
        status = "okay";
};

&usbdp_phy1_u3 {
        status = "okay";
};

#Set the "maximum-speed" property to inform the DWC3 driver to limit USB to USB2.0 only
&usbdrd_dwc3_1 {
        dr_mode = "host";
        maximum-speed = "high-speed";
        status = "okay";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

<!-- en PDF p.41; unit 236 -->

### 5.5 Type-C USB 2.0 は DTS の構成だけをタイプします {#55-type-c-usb-20-only-dts-configuration}

<!-- en PDF p.41; unit 237 -->

構成 1. 外部タイプCコントローラチップを搭載したハードウェア回路、PD対応のarch/arm64/boot/dts/rockchip/rk3588s-tablet-rk806-single.dtsiは、Type-C0 USB 2.0 OTG DTS設定用

<!-- en PDF p.41; unit 238 -->

```text
#USB2.0 PHY0 registers typec orientation switch, used to interact with the TCPM subsystem,
to obtain USB hot-plug information
&u2phy0 {
        orientation-switch;
        status = "okay";

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                u2phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG configuration
#Configure attribute "rockchip,sel-pipe-phystatus", indicating the selection of GRF control
pipe phystatus, replacing the control of USBDP PHY
#Configure attribute "rockchip,typec-vbus-det", indicating support for Type-C VBUS_DET
hardware design with a constant pull-up
#Configure attribute "rockchip,dis-u2-susphy", indicating the disabling of USB2 PHY driver's
dynamic entry into suspend mode
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Disable all related nodes of USBDP PHY0, keeping USBDP PHY0 in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
};

&dp0 {
        status = "disabled";
};

&usbdrd3_0 {
        status = "okay";
}

#Configure USB3.1 OTG0 Controller
#Configure "phys = <&u2phy0_otg>", i.e., not referencing USBDP PHY
#Configure maximum-speed = "high-speed", notifying the DWC3 driver to restrict USB to USB2.0
only
#Configure "snps,dis_u2_susphy_quirk", disabling the controller's hardware suspend usb2 phy
function, improving USB communication stability
#Configure "snps,usb2-lpm-disable", disabling the controller's Host mode LPM function,
improving USB peripheral compatibility
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        status = "okay";

        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#Configure external Type-C controller chip FUSB302
#Need to configure "I2C/interrupts/vbus-supply/usb_con" properties according to the actual
hardware design
#Need to configure the property remote-endpoint = <&u2phy0_orientation_switch> for
usbc0_orien_sw
&i2c8 {
        status = "okay";
        pinctrl-names = "default";
        pinctrl-0 = <&i2c8m2_xfer>;

        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;

                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        ......
                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&u2phy0_orientation_switch>;
                                        };
                                };
                        };

                };
        };
```

<!-- en PDF p.44; unit 242 -->

構成 2. 外部タイプCコントローラチップのないハードウェア回路、対応するデバイスは、Type-C0 USB 2.0 デバイス DTS 構成の arch/arm64/boot/dts/rockchip/rk3588-evb5-lp4.dtsi を参照

<!-- en PDF p.44; unit 243 -->

```text
#USB2.0 PHY0 OTG configuration
#Configure attribute "rockchip,sel-pipe-phystatus", indicating the selection of GRF control
pipe phystatus, replacing the control of USBDP PHY
#Configure attribute "rockchip,dis-u2-susphy", indicating the disabling of USB2 PHY driver's
dynamic entry into suspend mode
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Disable all related nodes of USBDP PHY0, keeping USBDP PHY0 in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#Configure USB3.1 OTG0 Controller
#Configure dr_mode = "peripheral", notifying the DWC3 driver to initialize in Device only
mode
#Configure "phys = <&u2phy0_otg>", i.e., not referencing USBDP PHY
#Configure maximum-speed = "high-speed", notifying the DWC3 driver to restrict USB to USB2.0
only
&usbdrd_dwc3_0 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
};
```

<!-- en PDF p.45; unit 245 -->

構成3。 外部タイプCコントローラチップのないハードウェア回路、OTG対応(CC～IDレベル変換回路)

<!-- en PDF p.45; unit 246 -->

```text
#USB2.0 PHY0 OTG configuration
#Configure attribute "rockchip,sel-pipe-phystatus", indicating the selection of GRF control
pipe phystatus, replacing the control of USBDP PHY
#Configure attribute "rockchip,dis-u2-susphy", indicating the disabling of USB2 PHY driver's
dynamic entry into suspend mode
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Disable all related nodes of USBDP PHY0, keeping USBDP PHY0 in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#Configure USB3.1 OTG0 Controller
#Configure dr_mode = "otg"
#Configure "phys = <&u2phy0_otg>", i.e., not referencing USBDP PHY
#Configure maximum-speed = "high-speed", notifying the DWC3 driver to restrict USB to USB2.0
only
#Configure "extcon" attribute, to support automatic switching between Device/Host mode
#Configure "snps,dis_u2_susphy_quirk", disabling the controller's hardware suspend usb2 phy
function, improving USB communication stability
#Configure "snps,usb2-lpm-disable", disabling the controller's Host mode LPM function,
improving USB peripheral compatibility
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

<!-- en PDF p.46; unit 247 -->

### 5.6 Type-A USB 3.1 DTS の設定 {#56-type-a-usb-31-dts-configuration}

<!-- en PDF p.46; unit 248 -->

arch/arm64/boot/dts/rockchip/rk3588-evb2-lp4.dtsi の DTS の設定については、USB30_2 HOST の DTS の構成を参照してください。

<!-- en PDF p.46; unit 249 -->

```text
#USB2.0 PHY3 configuration for "phy-supply" attribute, used to control the VBUS output of 5V
&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO configuration, controlled by this GPIO in the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#Enable USB3.1/SATA/PCIe Combo PHY
&combphy2_psu {
        status = "okay";
};

#Configure USB3.1 HOST2 Controller
&usbhost3_0 {
        status = "okay";
};

&usbhost_dwc3_0 {
        dr_mode = "host";
        status = "okay";
};
```

<!-- en PDF p.46; unit 250 -->

### 5.7 USB 2.0 DTS Type-A の構成 {#57-usb-20-dts-configuration-for-type-a}

<!-- en PDF p.46; unit 251 -->

arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsiのUSB 2.0 HOST0/1のDTS構成を参照して下さい。

<!-- en PDF p.46; unit 252 -->

```text
#USB2.0 PHY2/3 configuration for "phy-supply" attribute, used to control 5V VBUS output
&u2phy2_host {
        phy-supply = <&vcc5v0_host>;
};
&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
};

#VBUS GPIO configuration, controlled by this GPIO in the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB2.0 HOST0/1 Controller
&usb_host0_ehci {
        status = "okay";
};

&usb_host0_ohci {
        status = "okay";
};

&usb_host1_ehci {
        status = "okay";
};

&usb_host1_ohci {
        status = "okay";
};
```

<!-- en PDF p.47; unit 254 -->

### 5.8 マイクロ USB DTS の構成 {#58-micro-usb-dts-configuration}

<!-- en PDF p.47; unit 255 -->

RK3588 OTGは、マイクロUSB 2.0のインターフェース設計をサポートできます。 たとえば、arch/arm64/boot/dts/rockchip/rk3588-evb1-lp4.dtsi ファイルを取り出します。 DT の設定では、次のノードとプロパティが削除される必要があります。

<!-- en PDF p.47; unit 256 -->

1. usbc0 ノードと子ノード。

<!-- en PDF p.47; unit 257 -->

2. usbdp_phy0 ノードのオリエンテーションスイッチプロパティとポートサブノード。

<!-- en PDF p.47; unit 258 -->

3. usbdrd_dwc3_0ノードのusb-role-switchプロパティとポートサブノード。

<!-- en PDF p.47; unit 259 -->

4. u2phy0_otgノードのロックチップ、typec-vbus-detプロパティ。

<!-- en PDF p.47; unit 260 -->

5. ピンクセルノードの usb-typec サブノード。 DT の設定では、次のノードとプロパティーが追加される必要があります。

<!-- en PDF p.48; unit 261 -->

1. vcc5v0_otgノードは、vbus 供給を制御するために使用されます。

<!-- en PDF p.48; unit 262 -->

2. u2phy0_otgノードはvbus-supplyプロパティを追加します。

<!-- en PDF p.48; unit 263 -->

3. usbdrd_dwc3_0 ノードは extcon = &lt;&u2phy0&gt;; プロパティを追加します。

<!-- en PDF p.48; unit 264 -->

```text
[...]
# VBUS GPIO Configuration, control this GPIO in the USB2.0 PHY driver
vcc5v0_otg: vcc5v0-otg {
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_otg";
    regulator-min-microvolt = <5000000>;
    regulator-max-microvolt = <5000000>;
    enable-active-high;
    gpio = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc5v0_sys>;
    pinctrl-names = "default";
    pinctrl-0 = <&vcc5v0_otg_en>;
};

&pinctrl {
    usb {
        [...]
        vcc5v0_otg_en: vcc5v0-otg-en {
            rockchip,pins = <4 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};

[...]

# Configure status according to the actual design. If neither USB3 nor DP is used, it is
recommended to close all related nodes of USBDP PHY0 to reduce power consumption
&usbdp_phy0 {
    maximum-speed = "high-speed";
    status = "okay";
};

&usbdp_phy0_dp {
    status = "okay";
};

&usbdp_phy0_u3 {
    status = "okay";
};

&u2phy0 {
    status = "okay";
};

&u2phy0_otg {
    vbus-supply = <&vcc5v0_otg>;
    rockchip,sel-pipe-phystatus;
    rockchip,dis-u2-susphy;
    status = "okay";
};

&usbdrd_dwc3_0 {
    status = "okay";
    dr_mode = "otg";
    maximum-speed = "high-speed";
    extcon = <&u2phy0>;
    snps,dis_u2_susphy_quirk;
    snps,usb2-lpm-disable;
};
```

<!-- en PDF p.49; unit 266 -->

### Linux USB DT の設定のための 5.9 の検討 {#59-considerations-for-linux-usb-dt-configuration}

<!-- en PDF p.49; unit 267 -->

#### 5.9.1 USB DT 説明の重要な属性 {#591-important-attributes-of-usb-dt-explanation}

<!-- en PDF p.49; unit 268 -->

##### 5.9.1.1 USB のコントローラー {#5911-usb-controller}

<!-- en PDF p.49; unit 269 -->

1. 「usb-role-switch」は、標準の Type-C インターフェイス(PD コントローラーチップ搭載)にのみ使用されており、dr_mode 属性は「otg」として構成する必要があります。dr_mode が「otg」モードにない場合は、「usb-role-switch」の設定は行いません。

<!-- en PDF p.49; unit 270 -->

2. 「extcon」属性の主な機能の1つは、標準外型Cインタフェース(PDコントローラーチップ付き)のハードウェア回路設計に適した、OTGモードを動的に切り替えることです。USBマイクロインターフェイスやType-Aインタフェースなどのスイッチング、およびコントローラがOTGモードで構成される方式で、OTGモードの動的切り替えを実現します。

<!-- en PDF p.49; unit 271 -->

3. 「snps、dis_u2_susphy_quirk」はUSB 2.0で主にUSB通信の安定性を高めるために、USBコントローラーのハードウェアの自動中断機能を無効にします。

<!-- en PDF p.49; unit 272 -->

4. 「snps、usb2-lpm-disable」は、主にUSB 2.0で使用したホストモードでUSBコントローラーのLPM機能を無効化し、USB周辺機器との互換性を向上させるための仕組みです。

<!-- en PDF p.49; unit 273 -->

##### 5.9.1.2 USB2 PHY(シーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシーシー {#5912-usb2-phy}

<!-- en PDF p.49; unit 274 -->

1. 「vbus-supply」と「phy-supply」は、5VのVBUS出力を制御するために使われていますが、さまざまな使用シナリオがあります。 OTGポートに「vbus-supply」が使用され、VBUSの動的切り替えをサポートしています。 「phy- Supply」は、USB2 HOSTポートに使用され、システムが立ち上がる後、VBUS 5Vは常にあります。

<!-- en PDF p.49; unit 275 -->

2. 「ロックチップ、セルパイプフィスタ」、このプロパティは、GRF USB制御レジスタの設定、GRF制御パイプフィスタを選択してUSBDP PHYの制御を交換するために使用されます。 USB 2.0 専用ソリューションとして主に使用しています。 USBDP PHYが有効になっていない場合、このプロパティーは追加されなければなりません。そうしないと、USBデバイスは正常に動作できません。

<!-- en PDF p.49; unit 276 -->

3. Type-C VBUS_DETが常に高いのであるハードウェア設計を支えるのに「rockchip、typec-vbus-det」使用される;

<!-- en PDF p.49; unit 277 -->

4. 「ロックチップ、dis-u2-susphy」は、USB2 PHYドライバーの動的エントリを中断モードに無効化し、主にUSB 2.0のみソリューションで使用し、USB2 PHY出力クロックをUSBコントローラーに保つことができます。

<!-- en PDF p.50; unit 278 -->

##### 5.9.1.3 USBDPコンボPHY {#5913-usbdp-combo-phy}

<!-- en PDF p.50; unit 279 -->

1. 非機能型Cソリューションの「ロックチップ、dp-lane-mux」は、DPマッピング用のレーン番号を設定します。 DPは、例えば「ロックチップ、dp-lane-mux = &lt;2、3&gt;;」の2レーンまたは4レーンをサポートしています。」と、DP Lane0がUSBDP PHYのlane2にマッピングされ、DP Lane1はUSBDP PHYのlane3にマッピングされます。 同様に、「ロックチップ、dp-lane-mux = &lt;0、1、2、 3&gt;;" DP Lane0 が USBDP PHY の Lane0 にマッピングされていることを示します。

<!-- en PDF p.50; unit 280 -->

## 6. .. RK3588 USB OTGモード切替コマンド {#6-rk3588-usb-otg-mode-switching-commands}

<!-- en PDF p.50; unit 281 -->

RK3588 SDKは、USBメモリのOTG IDピンやType-Cインタフェースに依存するソフトウェアメソッドを介してホストモードまたは周辺モードに切り替えるためにUSB OTGを強制的にサポートします。 RK3588 Linux-5.10 カーネルは、USB OTG コントローラーを切り替えて、次の2つの方法で Peripheral モードまたは Host モードで動作させます。 注: 方法1は、USB DTSの正しい設定に依存し、Type-Cインタフェースなしでハードウェア回路設計にのみ適用されます。 方法2には制限はありません。 そのため、ソフトウェアやハードウェアが正しくマッチしているかどうかを未確認にすると、まずメソッド2を使うことをお勧めします。 方法1. [レガシー]

<!-- en PDF p.50; unit 282 -->

```text
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode
```

<!-- en PDF p.50; unit 283 -->

方法2. [新規]

<!-- en PDF p.50; unit 284 -->

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fc000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fc000000.usb/mode
```

<!-- en PDF p.50; unit 285 -->

## 7. . タイプCコントローラーチップサポートリスト {#7-type-c-controller-chip-support-list}

<!-- en PDF p.50; unit 286 -->

テーブル17タイプCコントローラーチップサポートリスト

<!-- en PDF p.51; unit 287 -->

| タイプCのコントローラーの破片 モデル | Linux-4.4 の | Linux-4.19 の特長 | Linux-5.10 | Linux-6.1 の | 説明 |
| --- | --- | --- | --- | --- | --- |
| ANX7411 | サポートされていません | サポートされていません | サポートされていません | 試験で | Linux-6.1 ソフトウェア ドライバーは、さらにデバッグされる機能がサポートされています。 |
| AW35615 | サポートされています | サポートされています | サポートされています | サポートされています | 使用するのに、十分にFUSB302と互換性がある DisplayPort Altモードとのよい両立性を推薦して下さい |
| ET7301B | サポートされています | サポートされています | サポートされています | サポートされています | FUSB302note1と完全互換性 |
| ET7303 | サポートされていません | サポートされています | サポートされています | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはRT1711note2に非常に類似しました |
| FUSB302 | サポートされています | サポートされています | サポートされています | サポートされています | RK3588 EVBでデフォルトで使用される破片。 |
| HUSB311 | サポートされていません | サポートされています | サポートされています | サポートされています | FUSB302と互換性のあるハードウェアを使用するのに推奨されますが、ソフトウェアドライバは互換性のない3です |
| RT1711H | サポートされていません | サポートされています | サポートされています | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはET7303note4に非常に類似しました |
| WUSB3801 | 一部のプロジェクトで使用されていないSDK | サポートされていません | サポートされていません | サポートされていません | 単一線通信機構、高い誤差率、安定した通信を保証することができない習慣。 |

<!-- en PDF p.51; unit 288 -->

注意1. Linux-4.4 は TCPM ソフトウェアフレームワークをサポートしていません。そのため、ハードウェアやソフトウェアを変更することなく直接交換できる FUSB302/ET7301B をサポートできるだけでなく、Linux-4.19/5.10 は、TCPM ソフトウェアフレームワークと TCPCI プロトコルをサポートし、TCPCI 標準に基づいて設計されたすべての Type-C コントローラチップと理論的に互換性があります(例: ET7303/HUSB311/RT1711H;注2。 小さなパッケージET7303(元の工場が大型パッケージを提供していないことが理解されています)は、RKプラットフォームで検証されています。 カーネルは、CONFIG_TYPEC_ET7303を別々に有効化する必要があります。 詳細なDTS設定については、usbc0ノードのセクション Type-C USB 3.1/DP Full Function DTS Configuration を参照して下さい。ノード名、reg アドレス、および互換性のある属性のみが変更される必要があります。注3. FUSB302はHUSB311と直接交換することができます。 カーネルは、CONFIG_TYPEC_HUSB311を別々に使用し、DTS設定ノートは、innote2と同じです。

<!-- en PDF p.52; unit 289 -->

注意4. RT1711HはFUSB302/ET7303と互換性があり、ソフトウェアドライバはET7303に非常に似ています。 カーネルは、CONFIG_TYPEC_RT1711Hを別々に有効化し、DTS設定ノートは、innote2と同じです。

<!-- en PDF p.52; unit 290 -->

## 8. . 参照文書 {#8-reference-documents}

<!-- en PDF p.52; unit 291 -->

1. 普遍的なシリアル バス タイプC ケーブルおよびコネクターの指定

<!-- en PDF p.52; unit 292 -->

2. Rockchip開発者ガイドUSB EN

## ソースの違いと適応ノート {#source-differences-and-adaptation-notes}

ソース例はパスケース、ノード名、コメント、ページ分割で異なります。 appendix は、別の代替ソースコードブロックを保持します。 1 つの実行可能なスクリプトではなく、独立した例です。 電源データは、所定のベンダーテストのシナリオにのみ適用され、このサイトでは検証を行わない。

どちらのソースもV1.3.0です。§3は4つの構成を言いますが、Config0–4のリストをリストします。 §5.1 EVBファイル名はチップDTSIパスと異なり、その後リストされている; ピンテーブルはR3588を綴ります。 §4.3.3 citesテーブル5は接続テーブルが6であるが、 これらは保持され、フラグが付けられ、予想される配線の修正ではありません。 マスロムはタイプC0 USB2.0を使用し、USBDP PHY0の供給とREXTを必要としています。RK3576 USB3.1のマスクローム方式を代替しません。

## 代替ソースコードの付録 {#alternate-source-original-code-appendix}

CN PDF p.18 · #102**

```text
&u2phy2 {
        status = "disabled";
};

&u2phy3 {
        status = "disabled";
};

&u2phy2_host {
        status = "disabled";
};

&u2phy3_host {
        status = "disabled";
};
```

CN PDF p.29 ・・・ #209**

```text
#USB3.1 OTG0 Controller
usbdrd3_0: usbdrd3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_0: usb@fc000000 {
                compatible = "snps,dwc3";
                ......
        };
};

#USB2.0 HOST0 Controller
usb_host0_ehci: usb@fc800000 {
        compatible = "generic-ehci";
        ......
};

usb_host0_ohci: usb@fc840000 {
        compatible = "generic-ohci";
        ......
};

#USB2.0 HOST1 Controller
```

CN PDF p.30・#210**

```text
usb_host1_ehci: usb@fc880000 {
        compatible = "generic-ehci";
        ......
};

usb_host1_ohci: usb@fc8c0000 {
        compatible = "generic-ohci";
        ......
};

#USB3.1 HOST2 Controller
usbhost3_0: usbhost3_0 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbhost_dwc3_0: usb@fcd00000 {
                compatible = "snps,dwc3";
                ......
        };
};

#USB3.1 OTG1 Controller
usbdrd3_1: usbdrd3_1 {
        compatible = "rockchip,rk3588-dwc3", "rockchip,rk3399-dwc3";
        ......
        usbdrd_dwc3_1: usb@fc400000 {
                compatible = "snps,dwc3";
                ......
        };
};
```

CN PDF p.30・#212**

```text
#USB2.0 PHY0
usb2phy0_grf: syscon@fd5d0000 {
                compatible = "rockchip,rk3588-usb2phy-grf", "syscon",
                             "simple-mfd";
                ......
                u2phy0: usb2-phy@0 {
                        compatible = "rockchip,rk3588-usb2phy";
                        ......
                        u2phy0_otg: otg-port {
                                #phy-cells = <0>;
                                status = "disabled";
                        };
                };
        };

#USB2.0 PHY1
usb2phy1_grf: syscon@fd5d4000 {
    ......
};
```

CN PDF p.31・#213**

```text
#USB2.0 PHY2
usb2phy2_grf: syscon@fd5d8000 {
    ......
};

#USB2.0 PHY3
usb2phy3_grf: syscon@fd5dc000 {
    ......
};

#USB3.1/DP Combo PHY0
usbdp_phy0: phy@fed80000 {
        compatible = "rockchip,rk3588-usbdp-phy";
        ......
        usbdp_phy0_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        usbdp_phy0_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/DP Combo PHY1
usbdp_phy1: phy@fed90000 {
    ......
};

#USB3.1/SATA/PCIe PHY2
combphy2_psu: phy@fee20000 {
        compatible = "rockchip,rk3588-naneng-combphy";
        ......
};
```

CN PDF p.31・#216**

```text
#USB2.0 PHY配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

#USB3.1/DP PHY0，需要根据硬件设计，配置属性"sbu1-dc-gpios"和"sbu2-dc-gpios"
&usbdp_phy0 {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio4 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
```

CN PDF p.32・#217**

```text
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy0_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

#USB3.1 OTG0 Controller
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#VBUS GPIO配置，在Type-C控制器芯⽚驱动中控制该GPIO
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PD0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&typec5v_pwren>;
};

#配置外置Type-C控制器芯⽚FUSB302
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
&i2c2 {
        status = "okay";
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio3>;
                interrupts = <RK_PB4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";
```

CN PDF p.33・#218**

```text
        ports {
                #address-cells = <1>;
                #size-cells = <0>;

                port@0 {
                        reg = <0>;
                        usbc0_role_sw: endpoint@0 {
                                remote-endpoint = <&dwc3_0_role_switch>;
                        };
                };
        };

        usb_con: connector {
                compatible = "usb-c-connector";
                label = "USB-C";
                data-role = "dual";
                power-role = "dual";
                try-power-role = "sink";
                op-sink-microwatt = <1000000>;
                sink-pdos =
                        <PDO_FIXED(5000, 1000, PDO_FIXED_USB_COMM)>;
                source-pdos =
                        <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)>;

                altmodes {
                        #address-cells = <1>;
                        #size-cells = <0>;

                        altmode@0 {
                                reg = <0>;
                                svid = <0xff01>;
                                vdo = <0xffffffff>;
                        };
                };

                ports {
                    ......
                };
        };
};
```

CN PDF p.33・#220**

```text
#配置外置Type-C控制器芯⽚HUSB311
&i2c2 {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

CN PDF p.34・#223**

```text
#USB2.0 PHY0配置"phy-supply"属性，⽤于控制VBUS输出5V
#注意：使⽤phy-supply，⽆法实现VBUS的动态开关。如果OTG独占GPIO，不与其他HOST共⽤，并且OTG需
要⽀持Device/HOST，则应该配置为"vbus-supply = <&vcc5v0_otg>"，才能实现VBUS动态开关。
&u2phy0_otg {
        phy-supply = <&vcc5v0_host>;
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB3.1/DP PHY0，只需配置DP使⽤lane2/3，驱动会⾃动分配lane0/1给USB3.1 Rx/Tx
#如果硬件设计DP使⽤lane0/1，则此处应配置"rockchip,dp-lane-mux = <0 1>"
#注意：实际电路中，即使未⽀持DP，也需要配置"rockchip,dp-lane-mux"，否则USBDP PHY驱动⽆法⾃
动分配lane给USB3.1
&usbdp_phy0 {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#配置"dr_mode"为"otg"，同时配置"extcon"属性，才能⽀持软件切换Device/Host mode
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

CN PDF p.34・#226**

```text
#USB2.0 PHY1配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
```

CN PDF p.35・#227**

```text
        status = "okay";
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host-regulator {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_sys>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#USB3.1/DP PHY1，配置DP使⽤lane0/1/2/3
#需要根据实际的硬件设计，配置属性"rockchip,dp-lane-mux"
#配置属性"maximum-speed"，通知USBDP驱动将USB限制为USB2.0 only
&usbdp_phy1 {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy1_dp {
        status = "okay";
};

&usbdp_phy1_u3 {
        status = "okay";
};

#配置属性"maximum-speed"，通知DWC3驱动将USB限制为USB2.0 only
&usbdrd_dwc3_1 {
        dr_mode = "host";
        maximum-speed = "high-speed";
        status = "okay";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

CN PDF p.35・#230**

```text
#USB2.0 PHY0注册typec orientation switch，⽤于与TCPM⼦系统交互，获取USB热拔插的信息
&u2phy0 {
```

CN PDF p.36・#231**

```text
        orientation-switch;
        status = "okay";

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                u2phy0_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
#配置属性"rockchip,dis-u2-susphy"，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
};

&dp0 {
        status = "disabled";
};

&usbdrd3_0 {
        status = "okay";
}

#配置USB3.1 OTG0 Controller
#配置"phys = <&u2phy0_otg>"，即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的稳定
性
#配置"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        status = "okay";
```

CN PDF p.37 · #232**

```text
        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_0_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#配置外置Type-C控制器芯⽚FUSB302
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
#需要配置usbc0_orien_sw的属性remote-endpoint = <&u2phy0_orientation_switch>
&i2c8 {
        status = "okay";
        pinctrl-names = "default";
        pinctrl-0 = <&i2c8m2_xfer>;

        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;

                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_0_role_switch>;
                                };
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        ......
                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;
```

CN PDF p.38・#233**

```text
                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&u2phy0_orientation_switch>;
                                        };
                                };
                        };

                };
        };
```

CN PDF p.38・#235**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "peripheral"，通知DWC3驱动初始化为Device only mode
#配置"phys = <&u2phy0_otg>"，即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的稳定
性
&usbdrd_dwc3_0 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
};
```

CN PDF p.39・#237**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy0 {
        status = "disabled";
};

&usbdp_phy0_dp {
        status = "disabled";
};

&usbdp_phy0_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "otg"
#配置"phys = <&u2phy0_otg>"，即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"extcon"属性，才能⽀持⾃动切换Device/Host mode
#配置"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的稳定
性
#配置"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usbdrd_dwc3_0 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
};
```

CN PDF p.39・#240**

```text
#USB2.0 PHY3配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
```

CN PDF p.40・#241**

```text
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PA1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#使能USB3.1/SATA/PCIe Combo PHY
&combphy2_psu {
        status = "okay";
};

#配置USB3.1 HOST2 Controller
&usbhost3_0 {
        status = "okay";
};

&usbhost_dwc3_0 {
        dr_mode = "host";
        status = "okay";
};
```

CN PDF p.40・#244**

```text
#USB2.0 PHY2/3配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy2_host {
        phy-supply = <&vcc5v0_host>;
};

&u2phy3_host {
        phy-supply = <&vcc5v0_host>;
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio4 RK_PB0 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_usb>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
```

CN PDF p.41 · #245**

```text
};

#USB2.0 HOST0/1 Controller
&usb_host0_ehci {
        status = "okay";
};

&usb_host0_ohci {
        status = "okay";
};

&usb_host1_ehci {
        status = "okay";
};

&usb_host1_ohci {
        status = "okay";
};
```

CN PDF p.41・#256**

```text
[...]
# VBUS GPIO 配置，在USB2.0 PHY驱动中控制该 GPIO
vcc5v0_otg: vcc5v0-otg {
    compatible = "regulator-fixed";
    regulator-name = "vcc5v0_otg";
    regulator-min-microvolt = <5000000>;
    regulator-max-microvolt = <5000000>;
    enable-active-high;
    gpio = <&gpio4 RK_PA7 GPIO_ACTIVE_HIGH>;
    vin-supply = <&vcc5v0_sys>;
    pinctrl-names = "default";
    pinctrl-0 = <&vcc5v0_otg_en>;
};
```

CN PDF コピー 295 · #257**

```text
&pinctrl {
    usb {
        [...]
        vcc5v0_otg_en: vcc5v0-otg-en {
            rockchip,pins = <4 RK_PA7 RK_FUNC_GPIO &pcfg_pull_up>;
        };
    };
};

[...]

# 按实际设计配置 status. 如果 USB3 和 DP 都不使⽤，建议关闭 USBDP PHY0 的所有相关节点，以降
低功耗
&usbdp_phy0 {
    maximum-speed = "high-speed";
    status = "okay";
};

&usbdp_phy0_dp {
    status = "okay";
};

&usbdp_phy0_u3 {
    status = "okay";
};

&u2phy0 {
    status = "okay";
};

&u2phy0_otg {
    vbus-supply = <&vcc5v0_otg>;
    rockchip,sel-pipe-phystatus;
    rockchip,dis-u2-susphy;
    status = "okay";
};

&usbdrd_dwc3_0 {
    status = "okay";
    dr_mode = "otg";
    maximum-speed = "high-speed";
    extcon = <&u2phy0>;
    snps,dis_u2_susphy_quirk;
    snps,usb2-lpm-disable;
};
```

CN PDF p.44・#276**

```text
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode
```

{% endraw %}
