---
title: RockchipLinux USB開発者ガイド:コントローラー、PHY、DTSおよびトラブルシューティング
description: 'RockchipLinux USB 開発者ガイド: コントローラー、PHY、DTS、トラブルシューティング・V2.4.0/V2.4.1'
excerpt: RockchipLinux USB開発者ガイド:コントローラー、PHY、DTSおよびトラブルシューティング
translation_key: 160-rockchip-linux-usb
slug: 160-rockchip-linux-usb
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- USB
- Linux
- PHY
- DWC2
- DWC3
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

プラットフォーム参照:ベンダーRK-KF-YF-096、中国V2.4.0と英語V2.4.1、Rockchip非MCU SoCsおよびLinux 4.4 + BSPをカバー。 特定の SoC、SDK/BSP、カーネルパッチ、コントローラーインスタンス、PHY/IOMUX、パワー、基板回路を確認します。 マッチングArmSoM基板が確認されていないため、ハードウェア検証は行いません。 コマンド、波形、パフォーマンスのクレームは、ArmSoM測定ではなく、ベンダーの例です。 中国語のボディは、そのソースを保持し、英語のみ情報を追加します。 EN / RU / DEは、英語のボディと中国語のみの追加を使用します。 ソースの例を難しめることは、無声に置換されません。代替ソースコードの付録は、ユニークな例を保持します。 ZHは中国図を使用しています。EN/RU/DEは英語の数字を使用します。そのうちのいくつかは中国のラベルを含んでいます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.8; unit 0 -->

## 1. . プロフィール {#1-overview}

<!-- en PDF p.8; unit 1 -->

### 1.1 RK USBのコントローラーの解決 {#11-rk-usb-controllers-solution}

<!-- en PDF p.8; unit 2 -->

Rockchip SoC は、通常、内蔵の USB コントローラーがいくつかあり、異なるコントローラーはそれぞれ独立しています。 チップ TRM の詳細情報は、こちらをご確認ください。 USB コントローラーは使用制限が限られているため、USB の設計スキームを決定する前に、システムの要件とコントローラの制限を明確にすることが重要です。 各チップの内蔵USBコントローラーは、表1-1に表示します。 表1-1 USB コントローラーリスト

<!-- en PDF p.9; unit 3 -->

| チップ | USB 2.0 のポスト(EHCI&OHCI) | USB HSIC(EHCI) | USB 2.0/3.0 OTG (DWC3/xHCI) | USB 2.0 OTG (DWC2) |
| --- | --- | --- | --- | --- |
| RK3399Pro | 2 | 1 | 2 | 0 |
| RK3399 | 2 | 1 | 2 | 0 |
| RK3368 | 1 | 1 | 0 | 1 |
| RK3366 | 1 | 0 | 1 | 1 |
| RK3328 | 1 | 0 | 1 | 1 |
| RK3288 | 0 | 1 | 0 | 2 (HOST+OTG) |
| RK3228 | 3 | 0 | 0 | 1 |
| RK312X | 1 | 0 | 0 | 1 |
| RK3188 | 1 | 1 | 0 | 1 |
| RK30XX | 1 | 0 | 0 | 1 |
| RK3308 | 1 | 0 | 0 | 1 |
| RK3326 | 0 | 0 | 0 | 1 |
| RK1808 | 1 | 0 | 1 | 0 |
| RK1108 | 1 | 0 | 0 | 1 |
| PX30 | 1 | 0 | 0 | 1 |
| RV1103 | 0 | 0 | 1 (OTG 2.0) | 0 |
| RV1103B | 0 | 0 | 1 (OTG 2.0) | 0 |
| RV1106 | 0 | 0 | 1 (OTG 2.0) | 0 |
| RV1109 | 1 | 0 | 1 (OTG 2.0) | 0 |
| RV1126 | 1 | 0 | 1 (OTG 2.0) | 0 |
| RV1126B | 1 | 0 | 1 (OTG 3.0) | 0 |
| RK3506 | 0 | 0 | 0 | 本体サイズ:2xOTG 2.0 |
| RK3528 | 1 | 0 | 1 (OTG 3.0) | 0 |
| RK3562 | 1 | 0 | 1 (OTG 3.0) | 0 |
| RK3576 | 0 | 0 | 2 (OTG 3.0) | 0 |
| RK3566 | 2 | 0 | 2 (OTG 2.0 + ホスト3.0) | 0 |
| RK3568 | 2 | 0 | 2 (OTG 3.0+ホスト3.0) | 0 |

<!-- en PDF p.10; unit 4 -->

| チップ | USB 2.0 のポスト(EHCI&OHCI) | USB HSIC(EHCI) | USB 2.0/3.0 OTG (DWC3/xHCI) | USB 2.0 OTG (DWC2) |
| --- | --- | --- | --- | --- |
| RK3588 | 2 | 0 | 3(2 x OTG 3.0 + 1 xホスト3.0) | 0 |
| RK3588S | 2 | 0 | 2(1 x OTG 3.0 + 1 xホスト3.0) | 0 |

<!-- en PDF p.10; unit 5 -->

注:

<!-- en PDF p.10; unit 6 -->

1. 表では、N は N 独立した USB コントローラーをサポートする数値 N を示します。

<!-- en PDF p.10; unit 7 -->

2. 表では、USB コントローラーが EHCI コントローラーと OHCI コントローラーを統合していることを示します。 「DWC3/xHCI」 は、USB コントローラーが DWC3 コントローラーと xHCI コントローラーを統合したことを示しています。

<!-- en PDF p.10; unit 8 -->

3. RK3288は2つの独立したDWC2のコントローラーを支えます。 1つのDWC2はOTG機能および他のDWC2だけホスト機能を支える。

<!-- en PDF p.10; unit 9 -->

4. RV1103/RV1106/RV1109/RV1126/RK3566 DWC3のコントローラーはOTG 2.0、サポート無しOTG 3.0を、最高の転送率です480 Mb/s (高速)支えます。

<!-- en PDF p.10; unit 10 -->

5. RK3588とRK3588SのUSBモジュールの違いは、RK3588SがType-C1(1 x USB 3.0 OTGコントローラー+ 1 x DPコントローラ+ 1 x USB3.0/DPコンボPHY + 1 x USB 2.0 PHYをサポートしていないことです)。

<!-- en PDF p.10; unit 11 -->

6. RK3588およびRK3588Sのホスト3.0のコントローラー(USB30_2インターフェイス)はUSB 3.0を支え、USB 2.0と下方に互換性がありません。

<!-- en PDF p.10; unit 12 -->

7. RV1103/RV1103B/RV1106 USB PHYはOTG_IDをサポートしないため、OTG Device/Hostモードスイッチはハードウェアによって自動的にサポートされません。 OTGモードを切り替えたい場合は、ソフトウェアでOTGモードを切り替えるには、Certificial USB Common Commandsを参照してください。

<!-- en PDF p.10; unit 13 -->

8. RK3506は、デュアルデバイス製品フォームに適用されることができる2つのフル機能のDWC2 OTGコントローラーをサポートしていますが、OTG0のみBC1.2充電検出とデバイスホットプラグ切断検出をサポートしています。 また、従来のUSB PHY VBUSDETとOTG_IDピンの代替としてVBUSおよびID電圧を検出するためにGPIOの使用をサポートできるRK3506 SDKのハードウェアおよびソフトウェアはGPIOの使用を支えます。

<!-- en PDF p.10; unit 14 -->

### 1.2 USB 2.0 ホスト {#12-usb-20-host}

<!-- en PDF p.10; unit 15 -->

互換性のある仕様ユニバーサルシリアルバスの仕様、リビジョン2.0強化ホストコントローラインタフェース仕様(EHCI)、リビジョン1.0オープンホストコントローラインターフェイス仕様(OHCI)、リビジョン1.0a機能サポート高速(480Mbps)、フルスピード(12Mbps)、低速(1.5Mbps)。 USB 2.0 ホスト コントローラーのブロック図は図 1-1 で示します。

<!-- en PDF p.11; unit 16 -->

![英語版テクニカルフィギュア PDF p.11](/docs/rockchip-linux-usb/assets/en-p011-figure-01.webp)

<!-- en PDF p.11; unit 17 -->

図1-1 USB 2.0 ホスト コントローラー ブロック図

<!-- en PDF p.11; unit 18 -->

### 本体:USB 2.0 OTG {#13-usb-20-otg}

<!-- en PDF p.11; unit 19 -->

対応規格は Universal Serial Bus Specification Revision 2.0 です。Host モードと Device モード、OTG ID の検出、ID 状態に応じたモード自動切り替えに対応します。ADP／SRP／HNP プロトコルには対応しません。Host モードでは High Speed・Full Speed・Low Speed、Device モードでは High Speed・Full Speed に対応します。Host モードは 9 チャネルです。Device モードは制御用 endpoint 0 に加えて 9 エンドポイント（IN 4、OUT 3、IN／OUT 2）を備えます。1024x35 bits の FIFO を一つ内蔵し、scatter／gather 機能付き内部 DMA、パケット単位の動的 FIFO メモリー割り当て、動的 FIFO サイズ設定に対応します。また、Device ロールでの Battery Charge と Uart Bypass Mode に対応します。

<!-- en PDF p.12; unit 20 -->

![英語版テクニカルフィギュア PDF p.12](/docs/rockchip-linux-usb/assets/en-p012-figure-01.webp)

<!-- en PDF p.12; unit 21 -->

図1-2 USB 2.0 OTGブロック図

<!-- en PDF p.12; unit 22 -->

### 1.4 USB 3.0 OTGの {#14-usb-30-otg}

<!-- en PDF p.12; unit 23 -->

多用性がある指定普遍的なシリアル バス3.0の指定、改訂1.0普遍的な連続バスの指定、統一されたシリアル バス(xHCI)のための修正2.0 eXtensibleのホスト コントローラー インターフェイス、修正1.1 DWC3の特徴 サポート制御/バルク(を含む流れ)/中断/絶縁転送 同時インおよびUSB 3.0のための出力転送 8Gbps帯域幅ディスクリプターキャッシングとデータプリフェッチングUSB 3.0デバイスまで7インチエンドポイントで、制御エンドポイント0から6アウトエンドポイントまで、コントロールエンドポイント0まで、13エンドポイント転送リソースまで、最大13エンドポイントの転送リソースを制限します。 各エンドポイントのフレキシブルエンドポイント設定には、複数のアプリケーション/USBset-configuration モードが搭載されています。ハードウェアはERDY を扱い、ストリームベースのバルクエンドポイントをバーストし、コントローラーの起動データの動きを自動で実行します。データのバッファ内の同時データと、柔軟な記述子が組み込まれています。この機能により、バッファー中断されたモデレーション、複数の転送、同時、制御、制御、制御、制御、 およびscatteredbufferingサポートUSB 3.0の二重Role装置(DRD)の特徴 静的な装置操作 静的なホスト操作 USB 3.0/USB 2.0 OTG USB 3.0 OTG ID UFP/DFPおよびUSB TypeCで定義されるデータ ロールのスワップ上の装置そしてB装置basing はUSB 3.0/USB 2.0 OTGのセッション要求の議定書(SRP)、対人通信の議定書(HNP)を支えません

<!-- en PDF p.13; unit 24 -->

役割のスワップ プロトコル(RSP) USB 3.0 xHCIのホストの特徴 サポート最大64装置サポート1の中断装置サポート1 USB 2.0の港および1つの超高速の港の同時USB 3.0/USB 2.0の交通、8.48Gbpsの帯域幅までサポート標準かオープンソースxHCIおよびクラス ドライバー サポートxHCIの Debugの機能

<!-- en PDF p.13; unit 25 -->

![英語版テクニカルフィギュア PDF p.13](/docs/rockchip-linux-usb/assets/en-p013-figure-01.webp)

<!-- en PDF p.13; unit 26 -->

図1-3 USB 3.0 OTGブロック図

<!-- en PDF p.13; unit 27 -->

### 1.5 USB 2.0 の PHY {#15-usb-20-phy}

<!-- en PDF p.13; unit 28 -->

USB 2.0 PHYは2つの設計、1つの港および2つの港を支えます。 図1-4は、2つのポートをサポートするブロック図です。

<!-- en PDF p.14; unit 29 -->

![英語版テクニカルフィギュア PDF p.14](/docs/rockchip-linux-usb/assets/en-p014-figure-01.webp)

<!-- en PDF p.14; unit 30 -->

図1-4 USB 2.0 PHYブロック図のホストポート:UTMI + OTGポートを介してUSB 2.0ホストコントローラに接続します。USB 3.0 OTGコントローラまたはUSB 2.0 ロジックモジュールをUTMI +経由で接続します。

<!-- en PDF p.14; unit 31 -->

### 1.6 Type-C USB 3.0 特長 {#16-type-c-usb-30-phy}

<!-- en PDF p.14; unit 32 -->

サポート USB 3.0 (SuperSpeed だけ) サポート DisplayPort 1.3 (RBR、HBR および HBR2 データ転送のみ) サポート DisplayPort AUX チャネル サポート USB TypeC および DisplayPort Alt モード サポート DisplayPort Alt モード TypeC、B、C、D、E および F のピナシグメント サポート ノーマルおよび折り返しのオリエンテーション

<!-- en PDF p.14; unit 33 -->

![英語版テクニカルフィギュア PDF p.14](/docs/rockchip-linux-usb/assets/en-p014-figure-02.webp)

<!-- en PDF p.14; unit 34 -->

図1-5 TypeC PHYブロック図

<!-- en PDF p.15; unit 35 -->

## 2. . ハードウェア回路と信号 {#2-hardware-circuits-and-signals}

<!-- en PDF p.15; unit 36 -->

### 2.1 USB 2.0 のホスト ハードウェア回路 {#21-usb-20-host-hardware-circuits}

<!-- en PDF p.15; unit 37 -->

この章では、USB 2.0 HOSTのハードウェア回路設計と信号を紹介します。 USBのタイプに従って

<!-- en PDF p.15; unit 38 -->

### 2.0 PHY は、一般的な USB 2.0 HOST ハードウェア回路と USB 2.0 HSIC ハードウェア回路に分けることができます。 {#20-phy-used-it-can-be-divided-into-common-usb-20-host-hardware-circuit-and-usb-20-hsic-hardware-circuit}

<!-- en PDF p.15; unit 39 -->

#### 2.1.1 USB 2.0 のホストの共通のハードウェア回路 {#211-usb-20-host-common-hardware-circuit}

<!-- en PDF p.15; unit 40 -->

USB 2.0は480MHzの時計で、USB 2.0 DP/DMラインの幅が7-8 MILおよび90 Ωのインピーダンスの差動であるべきであることを提案されます。 表面層のレイアウトと地面を覆い、エッジの干渉源がなく、右上および下層の他の信号ラインがない場合が良いです。 例(RK3399 SoCのUSB 2.0 HOSTハードウェア回路設計) USB 2.0 ホスト コントローラーの SoC ピンは図2-1 で示されます

<!-- en PDF p.15; unit 41 -->

![英語版テクニカルフィギュア PDF p.15](/assets/localized/figures/en/06232ec8ecf5a61a05d3.webp)

<!-- en PDF p.15; unit 42 -->

図2-1 USB 2.0 SoCのUSB 2.0 HOSTピン USB 2.0ホストVBUSの制御回路およびインタフェース回路は図2-2および図2-3で示されます

<!-- en PDF p.16; unit 43 -->

![英語版テクニカルフィギュア PDF p.16](/docs/rockchip-linux-usb/assets/en-p016-figure-01.webp)

<!-- en PDF p.16; unit 44 -->

図2-2 USB 2.0 ホスト VBUS 制御回路およびインターフェイス回路

<!-- en PDF p.16; unit 45 -->

![英語版テクニカルフィギュア PDF p.16](/docs/rockchip-linux-usb/assets/en-p016-figure-02.webp)

<!-- en PDF p.16; unit 46 -->

図2-3 USB 2.0ホストVBUS GPIOコントローラーピン

<!-- en PDF p.16; unit 47 -->

#### 2.1.2 USB 2.0 HSICハードウェア回路 {#212-usb-20-hsic-hardware-circuit}

<!-- en PDF p.16; unit 48 -->

HSIC(高速インターチップ)は240 MHz DDR信号を使用し、伝送速度は480 Mbpsで、USB 2.0と同じで、一般的なラインインピーダンスは50Ωです。 ラインの最大長がPCBの10cmを超えるべきではないことを示唆しています。 図2-4に示すように、USIC_STROBEは240MHz DDR信号ライン、USIC_DATAはデータラインです。 電源電圧は0.9Vおよび1.2Vだけであり、信号伝達の標準的な電圧はUSB 2.0 PHYより低い電力の消費がある1.2Vです。 例(RK3399 SoCのUSB 2.0 HSICハードウェア回路設計)

<!-- en PDF p.16; unit 49 -->

![英語版テクニカルフィギュア PDF p.16](/docs/rockchip-linux-usb/assets/en-p016-figure-03.webp)

<!-- en PDF p.16; unit 50 -->

図2-4 USB 2.0 HSIC ピン SOC

<!-- en PDF p.16; unit 51 -->

### 2.2 USB OTGハードウェア回路 {#22-usb-otg-hardware-circuits}

<!-- en PDF p.16; unit 52 -->

#### 2.2.1 USB 2.0 OTGハードウェア回路 {#221-usb-20-otg-hardware-circuit}

<!-- en PDF p.16; unit 53 -->

USB 2.0 OTG 関連のハードウェア信号: OTG_DP/OTG_DM: USB の差動信号 D+/D- は各信号ラインに 2.2Ω シリーズ抵抗を置く必要があります。 USB_DET: ホストまたはUSBの充電器に接続するかどうかを決定するためにOTGの周辺モードに使用する入力信号。 デフォルトは低レベル0Vです。 ホストまたはUSBの充電器に接続すると、高レベルは3.0~3.2 Vです。

<!-- en PDF p.17; unit 54 -->

USB_ID: ホストモードまたは周辺モードに切り替えるかどうかを決定するために使用される入力信号。 デフォルトは、高レベル1.8V(チップ内部のプルアップ)であり、OTGは周辺モードとして動作します。 USB_IDは、OTGホストケーブルに接続すれば地面にプルダウンされ、USBドライバは、USB_IDレベルが高電圧から低電圧に変化した場合、ホストモードにOTGを内蔵します。 USB_RBIAS:USB 2.0 PHYの基本的な抵抗。 抵抗器の抵抗はUSB信号の振幅に影響を及ぼすため、SDK参照回路図の抵抗設計を厳密に追従してください。 VCC5V0_OTG: OTGがPeripheralモードとして機能するとき、それはUSB_DETの入力起源信号です。 OTG がホストモードとして動作する場合、USB デバイス用の VBUS 5V を供給します。 USB_AVDD_1V0/USB_AVDD_1V8/USB_AVDD_3V3:USB 2.0 PHYのための電源。 USB 2.0 OTG PHY 電源: USB_AVDD_1V0、USB_AVDD_1V8、USB_AVDD_3V3 完全な USB 2.0 OTG の参照回路は図 2-5 _ 2-8 (PX30 EVB を参照)で示されます。

<!-- en PDF p.17; unit 55 -->

![英語版テクニカルフィギュア PDF p.17](/docs/rockchip-linux-usb/assets/en-p017-figure-01.webp)

<!-- en PDF p.17; unit 56 -->

図2-5 USB 2.0 OTG ピン SOC

<!-- en PDF p.18; unit 57 -->

![英語版テクニカルフィギュア PDF p.18](/docs/rockchip-linux-usb/assets/en-p018-figure-01.webp)

<!-- en PDF p.18; unit 58 -->

図2-6 USB 2.0 OTGマイクロインターフェイス

<!-- en PDF p.18; unit 59 -->

![英語版テクニカルフィギュア PDF p.18](/docs/rockchip-linux-usb/assets/en-p018-figure-02.webp)

<!-- en PDF p.18; unit 60 -->

図2-7 USB 2.0 OTG_DET回路

<!-- en PDF p.19; unit 61 -->

![英語版テクニカルフィギュア PDF p.19](/docs/rockchip-linux-usb/assets/en-p019-figure-01.webp)

<!-- en PDF p.19; unit 62 -->

図2-8 USB 2.0 OTG_DRV回路

<!-- en PDF p.19; unit 63 -->

#### 2.2.2 USB 3.0 OTGハードウェア回路 {#222-usb-30-otg-hardware-circuit}

<!-- en PDF p.19; unit 64 -->

USB 3.0 OTGの最大伝送速度は、USB 2.0 OTG機能と下向き互換性のある5Gbpsです。 物理的なインターフェイスはタイプCかタイプAです。 USB 3.0 OTGは3メートルおよび11インチのPCBまでの4ワイヤー 差動線信号ラインを支えます。 干渉を避け、電磁妨害を減らすために、5Gbps信号は長ケーブルで差動信号によって伝達されます。 図2-9〜2-14は、RK3399プラットフォームのType-C USB 3.0関連回路設計です。

<!-- en PDF p.19; unit 65 -->

![英語版テクニカルフィギュア PDF p.19](/docs/rockchip-linux-usb/assets/en-p019-figure-02.webp)

<!-- en PDF p.19; unit 66 -->

![英語版テクニカルフィギュア PDF p.19](/docs/rockchip-linux-usb/assets/en-p019-figure-03.webp)

<!-- en PDF p.20; unit 67 -->

![英語版テクニカルフィギュア PDF p.20](/docs/rockchip-linux-usb/assets/en-p020-figure-01.webp)

<!-- en PDF p.20; unit 68 -->

図2-9 Type-Cインタフェース定義

<!-- en PDF p.20; unit 69 -->

![英語版テクニカルフィギュア PDF p.20](/docs/rockchip-linux-usb/assets/en-p020-figure-02.webp)

<!-- en PDF p.20; unit 70 -->

図2-10 USB 3.0 OTGピンSoC

<!-- en PDF p.21; unit 71 -->

![英語版テクニカルフィギュア PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-01.webp)

<!-- en PDF p.21; unit 72 -->

図2-11 USB 3.0 OTG Type-Cインターフェース

<!-- en PDF p.21; unit 73 -->

![英語版テクニカルフィギュア PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-02.webp)

<!-- en PDF p.21; unit 74 -->

図2-12 USB 3.0 Type-C CC検出回路(FUSB302)

<!-- en PDF p.21; unit 75 -->

![英語版テクニカルフィギュア PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-03.webp)

<!-- en PDF p.21; unit 76 -->

![英語版テクニカルフィギュア PDF p.21](/docs/rockchip-linux-usb/assets/en-p021-figure-04.webp)

<!-- en PDF p.21; unit 77 -->

図2-13 USB 3.0 VBUS 制御回路-1 (GPIOによる制御)

<!-- en PDF p.22; unit 78 -->

![英語版テクニカルフィギュア PDF p.22](/docs/rockchip-linux-usb/assets/en-p022-figure-01.webp)

<!-- en PDF p.22; unit 79 -->

図2-14 USB 3.0 VBUS 制御-2 (RK818 による制御)

<!-- en PDF p.22; unit 80 -->

### 2.3 USB GPIOハードウェア回路 {#23-usb-gpio-hardware-circuit}

<!-- en PDF p.22; unit 81 -->

USB GPIO の使用シナリオは下記のものを含んでいます: VBUS の調整装置 GPIO: 出力するか、または 5V を消すためにホスト モードの VBUS 電圧制御のために使用される、VBUS の電圧レベルを検出するために、VBUS の電圧制御のために使用される VBUS の検出のために使用される、VBUSDET GPIO: 装置/ホスト モード間の動的切換えに使用されて、USB 充満検出の論理および USB PHY の動的電力消費管理の作戦を制御して下さい; OTG_ID GPIO: 装置/ホスト モード間の動的切換えに使用されて、 マイクロ/ミニ USB2.0 物理的なインターフェイスに通常使用される。 Type-C 物理インタフェースを使用する場合は、CC から ID 変換回路が必要です。 VBUS レギュレータGPIOはRockchipプラットフォーム上で一般的な使用方法であるため、このセクションではVBUSDETとOTG_ID GPIOのハードウェア回路設計のみについて説明します。 VBUSDETとOTG_ID PINがパッケージされていないチップ(例、RK3506G)の場合、USB 物理的なインタフェース ID 電圧レベル変更に基づいてデバイスホットプラグと自動切り替えのサポートが必要な場合は、USB VBUS および ID 電圧レベルの変更の GPIO 検出が必要です。

<!-- en PDF p.22; unit 82 -->

#### 2.3.1 USB VBUSDET GPIOハードウェア回路設計 {#231-usb-vbusdet-gpio-hardware-circuit-design}

<!-- en PDF p.22; unit 83 -->

VBUSDET GPIOは、一般的なUSB PHY VBUSDETと同様に、デバイスモードでホットプラグ検出に使用されます。 USB PHY VBUSDET PINがパッケージ化されていないチップ(例、RK3506G)では、VBUSDET GPIOはUSBの物理的なインターフェイスでVBUSの電圧レベルの変化を検出し、USB充電検出ロジックとUSB PHYの動的電力消費管理戦略を制御すると考えることができます。 VBUSDET GPIOの特定の使用例評価: USB PHY VBUSDET PINがパッケージされていないチップについては、VBUSDET GPIOは必須ではありません。デバイスモード接続の動作はVBUSDET GPIOに依存しないため、VBUSDET GPIOが必要であるシナリオ:

<!-- en PDF p.22; unit 84 -->

1. デバイスモードのOTG、USB充電検出機能やUSB PHYの動的管理を必要とする、運用電力消費を削減する。

<!-- en PDF p.22; unit 85 -->

2. デバイスモードのOTG、USB接続解除動作の検出を必要とする。ScenariosはVBUSDET GPIOを必要としません。

<!-- en PDF p.22; unit 86 -->

1. USB PHYのVBUSDET PINがパッケージ化されるチップ(例、RK3506B)、追加VBUSDETなし

<!-- en PDF p.23; unit 87 -->

GPIOが必要

<!-- en PDF p.23; unit 88 -->

2. ホストモード、デバイスモードの要件なし(ファームウェアの燃焼を除く)、VBUSDET GPIOは必要ありません。

<!-- en PDF p.23; unit 89 -->

3. デバイスモードのOTG、USB充電機能を必要としないし、USB PHYパワー消費量(つまり、システムが通常のモードでUSB2 PHYで常に動作させることを可能にする)の動的管理なしで、VBUSDET GPIOは省略することができます。 しかし、USBの接続解除動作を検知することができない結果も起こります。 USB の切断動作の検出が必要な場合は、USB コントローラーの中断に基づいて USB コントローラーのドライバの手動変更が必要です。 たとえばRK3506G_EVB1ハードウェア設計回路図を撮ると、VBUSDET GPIO回路設計図は図2-15に示します。 回路設計に留意するポイント: トランジスタは、入力VBUS電圧レベルを反転するUSBインターフェイス入力VBUSとVBUSDET GPIOの間に追加されます。 USBインタフェース入力VBUSが高レベルでの場合、対応するGPIOは低レベルです。 USBインターフェイス入力VBUSが低レベルである場合、対応するGPIOは高レベルです。 注: 入力VBUS電圧レベルを反転する目的は次のとおりです。 セルフパワードUSBデバイスの場合、デバイスの電源がない場合、ホストのVBUSからチップ側への漏れ電流を防ぐことができます。したがって、USBデバイスがホストに接続されるときに潜在的な問題を回避します。

<!-- en PDF p.23; unit 90 -->

![英語版テクニカルフィギュア PDF p.23](/docs/rockchip-linux-usb/assets/en-p023-figure-01.webp)

<!-- en PDF p.23; unit 91 -->

図2-15 USB VBUSDET GPIOハードウェア回路図

<!-- en PDF p.23; unit 92 -->

#### 2.3.2 USB OTG_ID GPIOハードウェア回路設計 {#232-usb-otg_id-gpio-hardware-circuit-design}

<!-- en PDF p.23; unit 93 -->

OTG_ID GPIOは、デバイス/ホストモード間の自動切り替えを実施するために使用され、通常、マイクロ/ミニUSB2.0の物理的インタフェースと組み合わせて使用されます。 Type-C 物理的なインターフェイスが使用される場合、CC から ID の変換回路が必要です。 OTG_ID GPIOの特定の使用例の評価:

<!-- en PDF p.24; unit 94 -->

USB PHYのID PINがパッケージされていないチップでは、デバイス/ホストモードの切り替えがUSB Common Commandsで説明するOTGスイッチコマンドによって達成できるため、ID GPIOは必須ではありません。 ID GPIO を考慮するべきシナリオ: OTG が、デバイス/ホストモードと入力した USB ケーブルに基づいて自動的に切り替えるモードの要件の間で切り替える必要がある。 ID GPIOの使用を必要としないシナリオ:

<!-- en PDF p.24; unit 95 -->

1. USB PHYのID PINがパッケージ化されているチップ(例、RK3506B)は追加のID GPIOを必要としません。

<!-- en PDF p.24; unit 96 -->

2. OTG は、デバイス/ホストモードを切り替える必要性を持っていますが、ソフトウェアスイッチコマンドを介して、デバイス/ホストモード間の動的切り替えを実行することは許されていません。 RK3506G Test1 ハードウェア設計回路を例にとらえ、図2-16に OTG_ID GPIO 回路設計が示されています。 回路設計に留意するポイント:IDの外部にプルアップ回路設計は必要ありません。 USB標準ケーブルのID設計は次のとおりです。USBデバイスケーブルのIDはフローティングを左にします。 USBホスト(OTG)ケーブルのIDは、GND、すなわちIDが低いため、OTGがホストモードで動作するべきことを示しています。 そのような標準ケーブルと互換性のあるためには、USB OTG_IDの回路設計は、デバイスモードに対応する、ID GPIOを弱めのプルアップにデフォルトで要求します。 OTGアダプターケーブルを差し込み、IDが低い場合は、ホストモードに切り替えます。

<!-- en PDF p.24; unit 97 -->

![英語版テクニカルフィギュア PDF p.24](/docs/rockchip-linux-usb/assets/en-p024-figure-01.webp)

<!-- en PDF p.24; unit 98 -->

図2-16 USB OTG_ID GPIOハードウェア回路図

<!-- en PDF p.25; unit 99 -->

## 3. . カーネル USB のコンフィグ {#3-kernel-usb-config}

<!-- en PDF p.25; unit 100 -->

USBモジュールの構成と保存は、他のカーネルモジュールと同じです。 デフォルト設定をインポートします。

<!-- en PDF p.25; unit 101 -->

```text
make ARCH=arm64 rockchip_defconfig
```

<!-- en PDF p.25; unit 102 -->

カーネルの設定を選択します。

<!-- en PDF p.25; unit 103 -->

```text
make ARCH=arm64 menuconfig
```

<!-- en PDF p.25; unit 104 -->

設定を保存します。

<!-- en PDF p.25; unit 105 -->

```text
make ARCH=arm64 savedefconfig
```

<!-- en PDF p.25; unit 106 -->

rockchip_defconfigの代わりに defconfig を使用する

<!-- en PDF p.25; unit 107 -->

### 3.1 USB の PHY のコンフィグ {#31-usb-phy-config}

<!-- en PDF p.25; unit 108 -->

```text
Device Drivers  --->
    PHY Subsystem  --->
        ...
        <*> Rockchip INNO USB2PHY Driver
        ...
        <*> Rockchip TYPEC PHY Driver
        ...
        <*> Rockchip INNO USB 3.0 PHY Driver
```

<!-- en PDF p.25; unit 109 -->

「RockchipイノシリコンIPブロックでUSB 2.0 PHYに「RockchipイノシシリコUSB2PHYドライバ」が使用されています。例えば、USB 3.0 PHY IPブロックに「RockchipTYPEドライバー」が使われています。 RK3399;「Rockchipイノ USB 3.0 PHY ドライバー」は、インノシリコン IP ブロックなど、USB 3.0 PHY に使用されます。 RK3328;

<!-- en PDF p.25; unit 110 -->

### 3.2 USBホストコンフィグ {#32-usb-host-config}

<!-- en PDF p.25; unit 111 -->

USBホストモジュールの構成は

<!-- en PDF p.25; unit 112 -->

```text
Device Drivers  --->
        [*] USB support  --->
-*- Support for Host-side USB
...
<*> xHCI HCD (USB 3.0) support
-*- Generic xHCI driver for a platform device
...
<*> EHCI HCD (USB 2.0) support
[ ]     Root Hub Transaction Translators
[*]     Improved Transaction Translator scheduling
<*> Generic EHCI driver for a platform device
...
<*> OHCI HCD (USB 1.1) support
< >     OHCI support for PCI-bus USB controllers
<*>     Generic OHCI driver for a platform device
```

<!-- en PDF p.26; unit 114 -->

USB のサポートを最初に「USB サポート」を選択して、コア サポートを追加してください。 USB HOST のコアサポートを追加するには、「ホスト側 USB のサポート」を選択します。 USB 1.1 HOST をサポートするOHCI 設定を選択します。 USB 2.0 HOST をサポートする EHCI 設定を選択します。 USB 3.0 HOST をサポートするxHCI の設定を選択します。 注:カーネルコアを切断するために、RK3308 で使用した rk3308_linux_defconfig は USB HOST をサポートしていません。 しかし、実際には、RK3308 SoCは1つのUSB 2.0ホストコントローラ(EHCI&OHCI)を統合しています。 OHCI/EHCI の設定と、RK3308 ボードで USB 2.0 HOST インターフェイスを使用する場合に関連するデバイスクラスドライバーを選択します。

<!-- en PDF p.26; unit 115 -->

### 3.3 USB OTGのコンフィグ {#33-usb-otg-config}

<!-- en PDF p.26; unit 116 -->

「DesignWare USB2 DRD Core Support」を選択し、USB 2.0 OTGコントローラードライバーのモードを選択します。 「DesignWare USB3 DRD Core Support」を選択し、USB 3.0 OTGコントローラードライバーのモードを選択します。

<!-- en PDF p.26; unit 117 -->

```text
Device Drivers  --->
    -*- Support for Host-side USB
    [*] USB support  --->
        ...
        <*> DesignWare USB2 DRD Core Support
                DWC2 Mode Selection (Dual Role mode)
        ...
        <*> DesignWare USB3 DRD Core Support
                DWC3 Mode Selection (Dual Role mode)
```

<!-- en PDF p.27; unit 118 -->

### 3.4 USBガジェットコンフィグ {#34-usb-gadget-config}

<!-- en PDF p.27; unit 119 -->

Rockchipプラットフォームは、USB Gadget ACM、RNDIS、MSC、MTP、PTP、アクセサリ、ADB、MIDI、オーディオ機能をサポートしています。 開発者は、実際の製品要件に応じてより多くのUSBガジェット機能を有効にすることができますが、同時に、Androidシステム内の初期ファイルを修正する必要があります。 (init.rk30board.usb.rcとinit.usb.configfs.rc)。

<!-- en PDF p.27; unit 120 -->

```text
DeviceDrivers  --->
    [*]USB support  --->
        [*] USB Gadget Support  --->
            ...
            USBGadget Drivers (USB functions configurable through configfs)  --->
                [ ]       Generic serial bulk in/out
                [*]       Abstract Control Model (CDC ACM)
                [ ]       Object Exchange Model (CDC OBEX)
                [ ]       Network Control Model (CDC NCM)
                [ ]       Ethernet Control Model (CDC ECM)
                [ ]       Ethernet Control Model (CDC ECM) subset
                [*]       RNDIS
                [ ]       Ethernet Emulation Model (EEM)
                [*]       Mass storage
                [ ]       Loopback and sourcesink function (for testing)
                [*]       Function filesystem (FunctionFS)
                [*]       MTP gadget
                [*]         PTP gadget
                [*]       Accessory gadget
                [*]         Audio Source gadget
                [*]       Uevent notification of Gadget state
                [ ]       Audio Class 1.0
                [ ]       Audio Class 2.0
                [*]       MIDI function
                [ ]       HID function
                [ ]       USB Webcam function
                [ ]       Printer function
```

<!-- en PDF p.27; unit 121 -->

### 3.5 USBデバイスクラスドライバーコンフィグ {#35-usb-device-class-driver-config}

<!-- en PDF p.27; unit 122 -->

#### 3.5.1 質量貯蔵クラスコンフィグ {#351-mass-storage-class-config}

<!-- en PDF p.27; unit 123 -->

U ディスクは SCSI デバイスに属しています。そのため、SCSI オプションは USB マスストレージの設定を有効にする前に設定する必要があります。

<!-- en PDF p.27; unit 124 -->

```text
Device Drivers --->
    SCSI device support --->
        <*> SCSI device support
[ ] SCSI: use blk-mq I/O path by default
[*] legacy /proc/scsi/ support
    *** SCSI support type (disk, tape, CD-ROM) ***
<*> SCSI disk support
< > SCSI tape support
< > SCSI OnStream SC-x0 tape support
< > SCSI CDROM support
<*> SCSI generic support
<*> SCSI media changer support
[*] Verbose SCSI error reporting (kernel size +=75K)
[*] SCSI logging facility
[*] Asynchronous SCSI scanning
    SCSI Transports  --->
[*] SCSI low-level drivers  --->
[ ] PCMCIA SCSI adapter support  ----
[ ] SCSI Device Handlers  ----
```

<!-- en PDF p.28; unit 126 -->

SCSIデバイスサポートを追加した後、USBサポートで「USBマスストレージサポート」を有効にできます。

<!-- en PDF p.28; unit 127 -->

```text
Device Driver --->
    [*] USB support  --->
        <*> USB Mass Storage support
```

<!-- en PDF p.28; unit 128 -->

#### 3.5.2 USBシリアルコンバータCONFIG {#352-usb-serial-converter-config}

<!-- en PDF p.28; unit 129 -->

USB 3Gモデムをサポート

<!-- en PDF p.28; unit 130 -->

```text
Device Driver --->
    [*] USB support  --->
        <*> USB Serial Converter support  --->
            <*>   USB driver for GSM and CDMA modems
```

<!-- en PDF p.28; unit 131 -->

```text
Device Driver --->
    [*] Network device support  --->
        <*>   PPP (point-to-point protocol) support
            <*>     PPP BSD-Compress compression
            <*>     PPP Deflate compression
            [*]     PPP filtering
            <*>     PPP MPPE compression (encryption)
            [*]     PPP multilink support
            <*>     PPP over Ethernet
            <*>     PPP over L2TP
            <*>     PPP on L2TP Access Concentrator
            <*>     PPP on PPTP Network Server
<*>     PPP support for async serial ports
<*>     PPP support for sync tty ports
```

<!-- en PDF p.29; unit 133 -->

PL2303 をサポートし、PL203 の次の構成を選択し、同時に「GSM および CDMA モデムの USB ドライバー」設定を無効にします。 それ以外の場合は、PL2303はUSB 3Gモデムとして誤認される場合があります。

<!-- en PDF p.29; unit 134 -->

```text
Device Driver --->
    [*] USB support  --->
        <*> USB Serial Converter support  --->
            <*> USB Prolific 2303 Single Port Serial Driver
```

<!-- en PDF p.29; unit 135 -->

USB GPS (u-blox 6 - GPSの受信機)を支えて下さい

<!-- en PDF p.29; unit 136 -->

```text
Device Drivers  --->
    [*] USB support --->
        [*] USB Modem (CDC ACM) support
```

<!-- en PDF p.29; unit 137 -->

#### 3.5.3 USB の隠されたコンフィグ {#353-usb-hid-config}

<!-- en PDF p.29; unit 138 -->

一般的なUSBマウスとキーボードをサポートするHID設定を選択します。

<!-- en PDF p.29; unit 139 -->

```text
Device Drivers  --->
    [*] HID support
        [*] USB HID transport layer
        [ ] PID device support
        [*] /dev/hiddev raw HID device support
```

<!-- en PDF p.29; unit 140 -->

#### 3.5.4 USB の網のコンフィグ {#354-usb-net-config}

<!-- en PDF p.29; unit 141 -->

USB Bluetoothのコンフィグ

<!-- en PDF p.30; unit 142 -->

```text
[*] Networking support  --->
    ...
    <*> Bluetooth subsystem support  --->
        Bluetooth device drivers  --->
            ...
            <*> HCI USB driver
            [*]   Broadcom protocol support (NEW)
            [*]   Realtek protocol support (NEW)
            ...
```

<!-- en PDF p.30; unit 143 -->

USB WIFIのCONFIGはWIFIのベンダー特別なドライバーを加えなければなりません。 USB のイーサネット インターフェイス

<!-- en PDF p.30; unit 144 -->

```text
Device Driver --->
    [*] Network device support  --->
        <*> USB Network Adapters  --->
            <*> USB CATC NetMate-based Ethernet device support
            <*> USB KLSI KL5USB101-based ethernet device support
            <*> USB Pegasus/Pegasus-II based ethernet device support
            <*> USB RTL8150 based ethernet device support
            <*> Realtek RTL8152/RTL8153 Based USB Ethernet Adapters
            < > Microchip LAN78XX Based USB Ethernet Adapters
            <*> Multi-purpose USB Networking Framework
            <*>     ASIX AX88xxx Based USB 2.0 Ethernet Adapters
            <*>     ASIX AX88179/178A USB 3.0/2.0 to Gigabit Ethernet
            -*- CDC Ethernet support (smart devices such as cable modems)
            <*> CDC EEM support
            -*- CDC NCM support
            < > Huawei NCM embedded AT channel support
            <*> CDC MBIM support
            <*> Davicom DM96xx based USB 10/100 ethernet devices
            < > CoreChip-sz SR9700 based USB 1.1 10/100 ethernet devices
            < > CoreChip-sz SR9800 based USB 2.0 10/100 ethernet devices
            <*> SMSC LAN75XX based USB 2.0 gigabit ethernet devices
            <*> SMSC LAN95XX based USB 2.0 10/100 ethernet devices
            <*> GeneSys GL620USB-A based cables
            <*> NetChip 1080 based cables (Laplink, ...)
            <*> Prolific PL-2301/2302/25A1/27A1 based cables
            <*> MosChip MCS7830 based Ethernet adapters
            <*> Host for RNDIS and ActiveSync devices
            <*> Simple USB Network Links (CDC Ethernet subset)
            [*]     ALi M5632 based 'USB 2.0 Data Link' cables
            [*]     AnchorChips 2720 based cables (Xircom PGUNET, ...)
            [*]     eTEK based host-to-host cables (Advance, Belkin, ...)
            [*]     Embedded ARM Linux links (iPaq, ...)
            [*]     Epson 2888 based firmware (DEVELOPMENT)
            [*]     KT Technology KC2190 based cables (InstaNet)
<*> Sharp Zaurus (stock ROMs) and compatible
<*> Conexant CX82310 USB ethernet port
<*> Samsung Kalmia based LTE USB modem
<*> QMI WWAN driver for Qualcomm MSM based 3G and LTE modems
<*> Option USB High Speed Mobile Devices
<*> Intellon PLC based usb adapter
<*> Apple iPhone USB Ethernet driver
<*> USB-to-WWAN Driver for Sierra Wireless modems
< > LG VL600 modem dongle
< > QingHeng CH9200 USB ethernet support
```

<!-- en PDF p.31; unit 146 -->

#### 3.5.5 USBカメラのConFIG {#355-usb-camera-config}

<!-- en PDF p.31; unit 147 -->

```text
Device Driver --->
    <*> Multimedia support  --->
        [*]   Media USB Adapters  --->
            *** Webcam devices ***
            <*> USB Video Class (UVC)
            [*] UVC input events device support
```

<!-- en PDF p.31; unit 148 -->

#### 3.5.6 USBオーディオコンフィグ {#356-usb-audio-config}

<!-- en PDF p.31; unit 149 -->

```text
Device Driver --->
    <*> Sound card support  --->
        <*> Advanced Linux Sound Architecture --->
            ...
            [*] USB sound devices   --->
                [*] USB Audio /MIDI driver
```

<!-- en PDF p.31; unit 150 -->

#### 3.5.7 USBハブコンフィグ {#357-usb-hub-config}

<!-- en PDF p.31; unit 151 -->

外部USBハブをサポートする「Disable External HUB」の設定を無効にします。

<!-- en PDF p.31; unit 152 -->

```text
Device Drivers --->
    [*] USB support --->
        -*- Support for Host-side USB
        ...
        [ ]     Disable external hubs
```

<!-- en PDF p.32; unit 153 -->

GPS、プリンター等、使用するUSB機器は多くあります。 それはベンダーによってカスタマイズされるドライバーか標準的なクラス ドライバーを必要とするかもしれません。 これらのUSBデバイスをサポートする必要がある場合は、インターネット経由で検索してサポートすることができます。 Rockchipプラットフォームには特別な要件はありません。これらの方法に直接参照できます。

<!-- en PDF p.33; unit 154 -->

## 4. . USB DTSの構成 {#4-usb-dts-configuration}

<!-- en PDF p.33; unit 155 -->

### 4.1 USB 2.0/3.0 PHY DTS {#41-usb-2030-phy-dts}

<!-- en PDF p.33; unit 156 -->

USB PHY は USB 2.0 に USB 3.0 の PHY 分けられます。 これらの2つのPHYは互いに独立しており、その特性はかなり異なっています。そのため、DTSを個別に構成する必要があります。 注:RK3399 SoCのUSB PHY DTS構成はより柔軟で複雑です、文書を参照してください:Rockchip_RK3399_Developer_Guide_USB_DTS_CN

<!-- en PDF p.33; unit 157 -->

#### 4.1.1 USB 2.0 の PHY DTS {#411-usb-20-phy-dts}

<!-- en PDF p.33; unit 158 -->

Rockchipシリーズ SoCs は、主に 2 つの USB 2.0 PHY IP を使用します。: インオシリコン IP と Synopsis IP. これらの2つのIPのハードウェア設計は異なっています、従って対応するPHY DTS構成はまた異なっています。 Rockchipシリーズのほとんど USB 2.0 PHYs は、Innosilicon IP を使用します。

<!-- en PDF p.33; unit 159 -->

1. USB 2.0 PHY DTSの構成文書Innosilicon USB 2.0 PHY DTSの構成文書(RK3188/RK3288)Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb2.txtのSynopsis USB 2.0 PHY DTSの構成文書(RK3188/RK3288 SoCのために) Documentation/devicetree/bindings/phy/rockchip-usb-phy.txt

<!-- en PDF p.33; unit 160 -->

2. USB 2.0 PHY DTS例(RK3399 USB 2.0 PHY0 DTS) USB 2.0 PHY の親ノード: RK3399 USB 2.0 PHY レジスタは GRF にあり、GRF ノードを USB 2.0 PHY の親として使用し、GRF のベースアドレスを使用します。 USB 2.0 PHY ノード: RK3399 USB 2.0 PHY はコンボフィーで、ホストポートと OTG ポートで構成されています。 両ポートは同じ参照入力クロックと同じ480MHzをクロックで使用しています。 また、USB PHY の設定で GRF の同じアドレスオフセットも使用します。 USB 2.0 PHY サブノード: 物理が提供する各ポートにサブノードが必要です。 サブノード名は、ホストポートまたはOTGポートを識別するために使われます。"otg-port"は、otgポートの名前で、ホストポートの名前です。 これらの2つのポートは異なる中断を持っています。

<!-- en PDF p.33; unit 161 -->

```text
grf: syscon@ff770000 {
    compatible = "rockchip,rk3399-grf", "syscon", "simple-mfd";
    reg = <0x0 0xff770000 0x0 0x10000>;
    #address-cells = <1>;
    #size-cells = <1>;
    u2phy0: usb2-phy@e450 {
        compatible = "rockchip,rk3399-usb2phy";
        reg = <0xe450 0x10>;
        clocks = <&cru SCLK_USB2PHY0_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        clock-output-names = "clk_usbphy0_480m";
        status = "disabled";

        u2phy0_host: host-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 27 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "linestate";
            status = "disabled";
        };

        u2phy0_otg: otg-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 103 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 104 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 106 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "otg-bvalid", "otg-id",
                              "linestate";
            status = "disabled";
        };
    };
};
```

<!-- en PDF p.34; unit 163 -->

ホストポートとOTGポートホストモードの場合、ボードDTSのUSB VBUS 5Vのレギュレータの設定が必要です。オプションのプロパティです。 例(RK3399 USB 2.0 ホスト VBUS 規制プロパティー) RK3399 USB 2.0 ホスト VBUS の制御方法: GPIO が高まると、VBUS 5V 出力が有効になります。GPIO が低くなると、VBUS 5V 出力はクローズされます。 DTSでは、レギュレータはGPIOを構成するのに使用されています。 それらの属性は「調整器-always-on」で、システムが起動した後、GPIOがVBUS 5V出力をシステムがシャットダウンするまで有効に引き上げられます。

<!-- en PDF p.34; unit 164 -->

```text
vcc5v0_host: vcc5v0-host-regulator {
    compatible = "regulator-fixed";
    enable-active-high;
    gpio = <&gpio4 25 GPIO_ACTIVE_HIGH>;
    pinctrl-names = "default";
    pinctrl-0 = <&host_vbus_drv>;
    regulator-name = "vcc5v0_host";
    regulator-always-on;
};

usb2 {
    host_vbus_drv: host-vbus-drv {
        rockchip,pins =
                <4 25 RK_FUNC_GPIO &pcfg_pull_none>;
    };
};
```

<!-- en PDF p.35; unit 166 -->

VBUS 5V に電力を供給するレギュレータ「vcc5v0_host」に「phy-supply」プロパティを設定します。 このように、PHYフレームワークのコアコードは、自動的に属性を解析し、USB VBUSに対応するGPIOを制御することになります。

<!-- en PDF p.35; unit 167 -->

```text
u2phy0_host: host-port {
    phy-supply = <&vcc5v0_host>;
    status = "okay";
};
```

<!-- en PDF p.35; unit 168 -->

#### 4.1.2 USB 3.0 の PHY DTS {#412-usb-30-phy-dts}

<!-- en PDF p.35; unit 169 -->

Rockchipシリーズ SoCs は主に USB 3.0 PHY IP の 3 つのタイプ C PHY IP、Innosilicon USB 3.0 PHY IP および Inosilicon USB 3.0 CombPhy IP の 3 つのタイプ C PHIP を使用します。 これらの3つのIPは異なるハードウェア設計を持っているので、対応するPHY DTS構成も異なります。

<!-- en PDF p.35; unit 170 -->

1. USB 3.0 PHY DTSの構成文書タイプC PHY DTSの構成文書(RK3399/RK3399Pro SoCのために) Documentation/devicetree/bindings/phy/phy-rockchip-typec.txt Inosilicon USB 3.0 PHY DTSの構成文書(RK3228H/RK3228 Socのために) Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb3.txt Inosilicon USB 3.0 Combphyの構成文書(RK1808 SoC、USB 3.0及びPCIe Combphyのため) Documentation/devicetree/bindings/phy/phy-rockchip-inno-combophy.txt

<!-- en PDF p.35; unit 171 -->

2. USB 3.0 PHY DTS例(RK3399 Type-C0 USB 3.0 PHY) Type-C PHYは、USB 3.0 SuperSpeed PHYとDisplayPort Transmit PHYの組み合わせです。 そのため、tcphy0には「tcphy0_dp」と「tcphy0_usb3」の2つのサブノードがあります。メインDTS属性の説明:ロックチップ、グラフ:sysconに「一般レジスタファイル」を管理するハンドル。ロックチップ、typec-conn-dir:タイプCコネクタのレジスタ。ロックチップ、usb3tousb2-en : type-c-c-c-conn-dirのレジスタは、タイプc-c-c-conn-dirのレジスタを強制的に強制します。 有効。ロックチップ、外部psm:タイプ-c phy外付けpsmクロックのレジスタ。ロックチップ、パイプスタタス:タイプ-c 物理パイプ状態のレジスタ。ロックチップ、アップハイドップセル:DPの型-c 生理学的選択のレジスタ。

<!-- en PDF p.36; unit 172 -->

```text
tcphy0: phy@ff7c0000 {
    compatible = "rockchip,rk3399-typec-phy";
    reg = <0x0 0xff7c0000 0x0 0x40000>;
    rockchip,grf = <&grf>;
    #phy-cells = <1>;
    clocks = <&cru SCLK_UPHY0_TCPDCORE>,
             <&cru SCLK_UPHY0_TCPDPHY_REF>;
    clock-names = "tcpdcore", "tcpdphy-ref";
    assigned-clocks = <&cru SCLK_UPHY0_TCPDCORE>;
    assigned-clock-rates = <50000000>;
    power-domains = <&power RK3399_PD_TCPD0>;
    resets = <&cru SRST_UPHY0>,
             <&cru SRST_UPHY0_PIPE_L00>,
             <&cru SRST_P_UPHY0_TCPHY>;
    reset-names = "uphy", "uphy-pipe", "uphy-tcphy";
    rockchip,typec-conn-dir = <0xe580 0 16>;
    rockchip,usb3tousb2-en = <0xe580 3 19>;
    rockchip,usb3-host-disable = <0x2434 0 16>;
    rockchip,usb3-host-port = <0x2434 12 28>;
    rockchip,external-psm = <0xe588 14 30>;
    rockchip,pipe-status = <0xe5c0 0 0>;
    rockchip,uphy-dp-sel = <0x6268 19 19>;
    status = "disabled";

    tcphy0_dp: dp-port {
        #phy-cells = <0>;
    };

    tcphy0_usb3: usb3-port {
        #phy-cells = <0>;
    };
};
```

<!-- en PDF p.36; unit 173 -->

注:RK3399には2種類のcの物理があり、ほぼ同じです。 このドキュメントは、DTSI の RK3399 USB 3.0 Type-C PHY の設定のみを記述します。 実際には、extcon属性やCCチップ(FUSB302)のハードウェア属性などのDTSに関連した構成があります。 詳細は「Rockchip_RK3399_Developer_Guide_USB_CN」をご覧ください。

<!-- en PDF p.36; unit 174 -->

### 4.2 USB 2.0 コントローラー DTS {#42-usb-20-controller-dts}

<!-- en PDF p.36; unit 175 -->

EHCI(Enhanced Host Controller Interfac)とOHCI(Open Host Controller Interface、USB 1.1、1.0)の2つの異なるアーキテクチャコントローラがあります。 DWC2(DesignWare Cores USB 2.0 Hi-Speed On-The-Go(OTG)、サポートUSB 2.0&1.1&1.0)

<!-- en PDF p.37; unit 176 -->

USB 2.0 コントローラー DTS の 2 つの異なるアーキテクチャについて、以下に説明します。

<!-- en PDF p.37; unit 177 -->

#### 4.2.1 USB 2.0 ホスト コントローラー DTS {#421-usb-20-host-controller-dts}

<!-- en PDF p.37; unit 178 -->

1. USB 2.0 ホストのコントローラー DTS の構成文書 Documentation/devicetree/bindings/usb/usb-ehci.txt Documentation/devicetree/bindings/usb/usb-ohci.txt

<!-- en PDF p.37; unit 179 -->

2. USB 2.0 ホスト コントローラー DTS 例 (RK3399 USB 2.0 Host0 EHCI および OHCI のコントローラーの DTS) EHCI のコントローラーの互換性は「一般的なehci」として固定され、OHCI のコントローラーの互換性は「ジェネリックohci」と固定されます。 また、EHCIとOHCIは同じ時計とフィックスを多重化します。 SoCのUSB 2.0ホストコントローラーがパワードメイン機能をサポートする場合にのみ、属性「パワードメイン」を設定する必要があります。

<!-- en PDF p.37; unit 180 -->

```text
usb_host0_ehci: usb@fe380000 {
    compatible = "generic-ehci";
    reg = <0x0 0xfe380000 0x0 0x20000>;
    interrupts = <GIC_SPI 26 IRQ_TYPE_LEVEL_HIGH 0>;
    clocks = <&cru HCLK_HOST0>, <&cru HCLK_HOST0_ARB>,
             <&cru SCLK_USBPHY0_480M_SRC>;
    clock-names = "hclk_host0", "hclk_host0_arb", "usbphy0_480m";
    phys = <&u2phy0_host>;
    phy-names = "usb";
    power-domains = <&power RK3399_PD_PERIHP>;
    status = "disabled";
};

usb_host0_ohci: usb@fe3a0000 {
    compatible = "generic-ohci";
    reg = <0x0 0xfe3a0000 0x0 0x20000>;
    interrupts = <GIC_SPI 28 IRQ_TYPE_LEVEL_HIGH 0>;
    clocks = <&cru HCLK_HOST0>, <&cru HCLK_HOST0_ARB>,
             <&cru SCLK_USBPHY0_480M_SRC>;
    clock-names = "hclk_host0", "hclk_host0_arb", "usbphy0_480m";
    phys = <&u2phy0_host>;
    phy-names = "usb";
    power-domains = <&power RK3399_PD_PERIHP>;
    status = "disabled";
};
```

<!-- en PDF p.38; unit 181 -->

#### 4.2.2 USB 2.0 OTG のコントローラー DTS {#422-usb-20-otg-controller-dts}

<!-- en PDF p.38; unit 182 -->

1. USB 2.0 OTG コントローラー DTS の構成文書 USB 2.0 OTG は DWC2 のコントローラーを使用します。 Linux-4.4 カーネルでは、DWC2 コントローラードライバーは 2 つのバージョン (dwc2 ドライバーと dwc_otg_310 ドライバー) を持っています。 それらの中, dwc_otg_310ドライバは、RK3288 / RK3368 SoCのためにのみ使用されるドライバの古いバージョンです. Linux-4.19 カーネルでは、DWC2 コントローラーは、すべての SoC の dwc2 ドライバーバージョンを使用し、旧 dwc_otg_310 ドライバーと互換性がありません。 DWc2ドライバ(Linux-4.4および新しいカーネル用)用のDTS設定ファイル Documentation/devicetree/bindings/usb/dwc2.txt Documentation/devicetree/bindings/usb/generic.txt DTSの設定文書 dwc_otg_310ドライバ(Linux-4.4、RK3288/RK3368 SoCのみ) Documentation/devicetree/bindings/usb/rockchip-usb.txt

<!-- en PDF p.38; unit 183 -->

2. USB 2.0 OTG コントローラー例(RK3328 USB 2.0 OTG) 主な属性は次のとおりです。 dr_mode: は "host" の 1 つになります。 "peripheral" と "otg" (usb/generic.txt を参照)。 g-rx-fifo サイズ: rx の fifo サイズ ガジェットモードでのサイズ。 g-np-tx-fifo サイズ: ガジェットモードの非周期的なtxの fifo サイズのサイズ。 g-tx-fifo サイズ: tx のエンドポイントあたりtxの fifoのサイズ(ep0を除く) ガジェットモードでは モード。 g-use-dma: ガジェットドライバでdmaの使用を有効にします。 phys: phyプロバイダーのスペクシファイバ。 物理名: "usb2-phy" になります。 それらの中では、デバイスモードのfifo設定には「g-np-tx-fifo-size」と「g-rx-fifo-size」が使われ、実際のUSBデバイスアプリケーションにaccrodingを設定できます。 要件は、次の通り記述されます。

<!-- en PDF p.38; unit 184 -->

1. "g-np-tx-fifo-size" は、デバイスのエンドポイント 0 の fifo を設定しています。 16 に固定することをお勧めします(ユニット: 4バイト)。

<!-- en PDF p.38; unit 185 -->

2. "g-rx-fifo-size" は、デバイス出力エンドポイントの受信ファイバを設定します。 アウトエンドポイントは、受信するファイフォを共有します。 275(単位:4バイト)に固定することをお勧めします。

<!-- en PDF p.38; unit 186 -->

3. 「g-tx-fifo-size」は、エンドポイント内のデバイス送信のfifoを設定し、各Inエンドポイントに専用の送信ファイフォを持っています。 対応するtx-fifoは、実際に使用しているInエンドポイントの数に応じて設定できます。 tx-fifo の設定を行う場合、次の2つの原則があります。

<!-- en PDF p.38; unit 187 -->

1. tx-fifoはEPのmax-packetより小さいことができません;

<!-- en PDF p.38; unit 188 -->

2. tx-fifo が大きいほど、伝送性能が向上します。tx-fifo が十分に大きい場合は、EP の max-packet よりも 2 倍以上の設定をおすすめします。

<!-- en PDF p.38; unit 189 -->

```text
usb20_otg: usb@ff580000 {
    compatible = "rockchip,rk3328-usb", "rockchip,rk3066-usb",
                 "snps,dwc2";
    reg = <0x0 0xff580000 0x0 0x40000>;
    interrupts = <GIC_SPI 23 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru HCLK_OTG>, <&cru HCLK_OTG_PMU>;
    clock-names = "otg", "otg_pmu";
    dr_mode = "otg";
    g-np-tx-fifo-size = <16>;
    g-rx-fifo-size = <275>;
    g-tx-fifo-size = <256 128 128 64 64 32>;
    g-use-dma;
    phys = <&u2phy_otg>;
    phy-names = "usb2-phy";
    status = "disabled";
};
```

<!-- en PDF p.39; unit 191 -->

### 4.3 USB 3.0 コントローラー DTS {#43-usb-30-controller-dts}

<!-- en PDF p.39; unit 192 -->

#### 4.3.1 USB 3.0 ホスト コントローラー DTS {#431-usb-30-host-controller-dts}

<!-- en PDF p.39; unit 193 -->

USB 3.0 ホスト コントローラーは xHCI、DWC3 OTG IP で統合されるので、xHCI のために別に DTS を構成する必要はありません。 DWC3 DTS の設定だけをし、DWC3 の "dr_mode" 属性を "otg" または "host" に設定します。

<!-- en PDF p.39; unit 194 -->

#### 4.3.2 USB 3.0 OTG コントローラー DTS {#432-usb-30-otg-controller-dts}

<!-- en PDF p.39; unit 195 -->

1. USB 3.0 OTG コントローラー DTS の構成文書 USB 3.0 OTG は DWC3 のコントローラーを使用します。 Linux-4.4 と Linux-4.19 以降はカーネルバージョンが異なる USB があります。

<!-- en PDF p.39; unit 196 -->

3.0 OTG DTS の設定は Linux-4.19 USB DWC3 コントローラーのドライバーが Linux-4.4 と比較される大幅に改善されたので(特定の相違のために、 USB 3.0 OTGドライバを参照して下さい) Linux-4.4 USB 3.0 OTGコントローラー DTS構成文書 Documentation/devicetree/bindings/usb/dwc3.txt (DWC3のコントローラーの共通の属性構成記述) Documentation/devicetree/bindings/usb/generic.txt (USBのコントローラーの共通属性構成記述) 文書/devicetree/bindings/usb/rockchip、dwc3.txt (RK3399/RK1808 SoCのため) ドキュメンテーション/デvicetree/bindings/usb/rockchip-inno,dwc3.txt (RK3328/RK3228H SoC用) Linux-4.19 と新しいカーネル USB 3.0 OTG コントローラー DTS 構成文書 Documentation/devicetree/bindings/usb/dwc3.txt (DWC3 コントローラー共通属性設定説明) Documentation/devicetree/bindings/usb/generic.txt (USB コントローラー共通属性構成説明)

<!-- en PDF p.40; unit 197 -->

ドキュメンテーション/デvicetree/bindings/usb/rockchip-inno、dwc3.txt (RK3328/RK3228H SoC用) Linux-4.4と4.19 USB 3.0コントローラー間のDTS構成の違い DWC3のパワードメイン、リセットおよびextcon属性は異なる参照の場所を持っています。 Linux-4.4 カーネルでは、DWC3 コントローラーの親ノード(usbdrd3)にこれらの 3 つの属性が配置され、Linux-4.19 カーネルでは、これらの 3 つの属性は DWC3 コントローラーの子ノード (usbdrd_dwc3) に移動します。Type-C を Type-A USB 2.0/3.0 OTG DTS に構成すると、 USB コントローラーのサブノード(usbdrd_dwc3)で extcon 属性の設定を Linux-4.19 カーネルで OTG モードを切り替えるソフトウェアをサポートする必要はありますが、Linux-4.4 カーネルでは使用できません。

<!-- en PDF p.40; unit 198 -->

2. USB 3.0 OTGコントローラー DTS 例 (Linux-4.4 カーネルの RK3399 USB 3.0 OTG DTS) USB 3.0 OTG DTS には、親ノード「usbdrd3_0」と子ノード「usbdrd_dwc3_0」が付属しています。 RK3328/RK3228H 対応のDWC3コントローラー以外では、親ノードの互換性のある属性は「ロックチップ、rk3399-dwc3」を追加する必要があります。 SoC の子ノードは "snps, dwc3" として構成されます。 親ノードの役割は、クロック、パワードメイン、リセットなどのチップレベルの関連属性を構成することです。 子ノードの役割は、すべての SoC の DWC3 コントローラーに quirk 属性が適用できるコントローラー関連の属性を構成することです。

<!-- en PDF p.40; unit 199 -->

```text
usbdrd3_0: usb0 {
        compatible = "rockchip,rk3399-dwc3";
        clocks = <&cru SCLK_USB3OTG0_REF>, <&cru SCLK_USB3OTG0_SUSPEND>,
             <&cru ACLK_USB3OTG0>, <&cru ACLK_USB3_GRF>;
        clock-names = "ref_clk", "suspend_clk",
                  "bus_clk", "grf_clk";
        power-domains = <&power RK3399_PD_USB3>;
        resets = <&cru SRST_A_USB3_OTG0>;
        reset-names = "usb3-otg";
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        status = "disabled";

        usbdrd_dwc3_0: dwc3@fe800000 {
            compatible = "snps,dwc3";
            reg = <0x0 0xfe800000 0x0 0x100000>;
            interrupts = <GIC_SPI 105 IRQ_TYPE_LEVEL_HIGH 0>;
            dr_mode = "otg";
            phys = <&u2phy0_otg>, <&tcphy0_usb3>;
            phy-names = "usb2-phy", "usb3-phy";
            phy_type = "utmi_wide";
            snps,dis_enblslpm_quirk;
            snps,dis-u2-freeclk-exists-quirk;
            snps,dis_u2_susphy_quirk;
            snps,dis-del-phy-power-chg-quirk;
            snps,tx-ipgap-linecheck-dis-quirk;
            snps,xhci-slow-suspend-quirk;
            snps,xhci-trb-ent-quirk;
            snps,usb3-warm-reset-on-resume-quirk;
        status = "disabled";
    };
};
```

<!-- en PDF p.41; unit 201 -->

### 4.4 USB GPIO DTS の USB の GPIO DTS {#44-usb-gpio-dts}

<!-- en PDF p.41; unit 202 -->

Linux-6.1 以降では、Rockchip SDK は、ドライバー drivers/extcon/extcon-usb-gpio.c を使用して USB VBUSDET/GPIO 機能をサポートしています。 このドライバは、VBUSDET/GPIO割込みの初期化と割込み処理を管理し、extconメッセージ管理機構を通じてUSB PHYドライバーに通知を送信します。 続いて、USB PHY ドライバーでは、EXTCON_USB/EXTCON_USB_HOST のステータスに基づいて、USB デバイスと OTG モード切り替え用のホットプラグ検出を完了します。 詳細なソフトウェア処理手順については、関連するセクションUSB GPIOドライバとソフトウェア処理フローを参照してください。

<!-- en PDF p.41; unit 203 -->

#### 4.4.1 USB VBUSDET GPIO DTS {#441-usb-vbusdet-gpio-dts}

<!-- en PDF p.41; unit 204 -->

RK3506G EVB1の設計を例にとらえ、USB VBUSDET GPIOハードウェア回路設計に基づいて、VBUSDET GPIOはGPIO1_C5に対応し、DTSリファレンス構成は次の通りです。

<!-- en PDF p.41; unit 205 -->

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        /* The hardware design inverts the voltage level, so it must be configured as
GPIO_ACTIVE_LOW here. */
        vbus-gpio = <&gpio1 RK_PC5 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_extcon_vbus>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_vbus: usb-extcon-vbus {
                rockchip,pins = <1 RK_PC5 RK_FUNC_GPIO &pcfg_pull_none>;
            };
        };
};

&u2phy_otg0 {
        /* Add the property rockchip,gpio-vbus-det, indicating that the PHY driver supports
VBUS GPIO detection method. */
        rockchip,gpio-vbus-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- en PDF p.42; unit 206 -->

注:VBUSDET GPIO回路をサポートしていないパッケージ化されていないハードウェア設計ではないUSB PHY VBUSDET PINの場合、前述のVBUSDET GPIO DTS構成は必要ありません。 しかし、u2phy_otg0 ノードの "rockchip,vbus-always-on" という属性を追加する必要があります。充電検出機能の非アクティブ化と、USB2 PHY OTG0 ポートの動的中断エントリ機能を示す必要があります。

<!-- en PDF p.42; unit 207 -->

```text
&u2phy_otg0 {
        rockchip,vbus-always-on;
};
```

<!-- en PDF p.42; unit 208 -->

#### 4.4.2 USB OTG_ID GPIO DTS {#442-usb-otg_id-gpio-dts}

<!-- en PDF p.42; unit 209 -->

RK3506G TEST1の設計を例にとらえ、USB OTG_ID GPIOハードウェア回路設計に基づいて、ID GPIOはGPIO3_B4に対応し、DTSリファレンス構成は次の通りです。

<!-- en PDF p.42; unit 210 -->

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* Must set pinctrl-names to "default", otherwise the pcfg_pull_up configuration
will not take effect. */
        pinctrl-names = "default";
        pinctrl-0 = <&usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
                        /* The ID should be internally pulled high by default, so it should
be configured as pcfg_pull_up. */
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

&u2phy_otg0 {
        /* Add the property rockchip,gpio-id-det, indicating that the PHY driver supports ID
GPIO detection method. */
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- en PDF p.43; unit 211 -->

#### 4.4.3 USB VBUSDET/OTG_ID GPIO DTS {#443-usb-vbusdetotg_id-gpio-dts}

<!-- en PDF p.43; unit 212 -->

ID PIN と USB_VBUSDET PIN のどちらもパッケージ外に引き出されていないチップ（RK3506G など）で、GPIO による VBUS 検出と ID 検出の両方が必要な場合は、RK3506G TEST1 リファレンス設計に基づく次の DTS 設定を参照してください。

<!-- en PDF p.43; unit 213 -->

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        vbus-gpio = <&gpio3 RK_PB2 GPIO_ACTIVE_LOW>;
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* Must set pinctrl-names to "default", otherwise the pcfg_pull_up configuration
will not take effect. */
        pinctrl-names = "default";
        /* pinctrl-0 references both usb_extcon_vbus and usb_extcon_id simultaneously. */
        pinctrl-0 = <&usb_extcon_vbus &usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };

                usb_extcon_vbus: usb-extcon-vbus {
                        rockchip,pins = <3 RK_PB2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

&u2phy_otg0 {
        rockchip,gpio-vbus-det;
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- en PDF p.44; unit 214 -->

## 5. .. USBドライバ開発 {#5-usb-driver-development}

<!-- en PDF p.44; unit 215 -->

### 5.1 Linux USBドライバフレームワーク {#51-linux-usb-driver-framework}

<!-- en PDF p.44; unit 216 -->

Linux USB プロトコルスタックは、下図 5-1 に示すようにレイヤー化されたアーキテクチャです。 左はUSBデバイスドライバで、右はUSBホストドライバーであり、下部層はRockchipSoCの異なるUSBコントローラーとPHYのドライバです。

<!-- en PDF p.44; unit 217 -->

![英語版テクニカルフィギュア PDF p.44](/docs/rockchip-linux-usb/assets/en-p044-figure-01.webp)

<!-- en PDF p.44; unit 218 -->

図5-1 Linux USBドライバフレームワーク

<!-- en PDF p.44; unit 219 -->

### 5.2 USB PHY ドライバー {#52-usb-phy-drivers}

<!-- en PDF p.44; unit 220 -->

今回は、PHYのドライバーコードを簡略的に紹介します。 ハードウェアフレームワークについてもっと知りたい場合は、説明を登録し、PHYの信号調整をしてください。チップTRMとUSB SQツールのドキュメント「Rockchip_Introduction_USB_SQ_Tool_CN」を参照してください。

<!-- en PDF p.44; unit 221 -->

#### 5.2.1 USB 2.0 PHY ドライバー {#521-usb-20-phy-driver}

<!-- en PDF p.44; unit 222 -->

Rockchip SoCs は、主に 2 つの USB 2.0 PHY IP を使用します。: インオシリコン IP と Synopsis IP. これらの2つのIPのハードウェア設計は異なっています、従って別のUSB PHYのドライバーは要求されます。 同時に、同じUSB 2.0 PHY IPのSoCsは、専用のドライバーを持つ各SoCの代わりに、同じドライバを使用します。

<!-- en PDF p.45; unit 223 -->

1. USB 2.0 PHT のドライバーコード Inosilicon USB 2.0 PHY のドライバーコード drivers/phy/phy-rockchip-inno-usb2.c Synopsis USB 2.0 PHY のドライバーコード(RK3188/RK3288 のためにだけ使用される): drivers/phy/rockchip/phy-rockchip-usb.c は時間のための、RK3188/RK3288 の使用Innoilicon IP のこの章主に導入します Inosilicon IP.

<!-- en PDF p.45; unit 224 -->

2. USB の指定と十分に迎合的な Inosilicon USB 2.0 PHY IP の特徴 Rev 2.0 サポート 480Mbps/12Mbps/1.5Mbps のシリアル データ伝送 サポート USB2.0 で定義されるすべてのテスト モードを支えて下さい 指定 1 つの PHY の 1 つの港か 1 つの PHY (1 つの OTG 港および 1 つのホスト 港と迎合的) OTG 港サポート二重ロール装置の完全なサポート電池 1.2 指定

<!-- en PDF p.45; unit 225 -->

3. USB 2.0 PHY ドライバーの重要な構造 USB 2.0 PHY ドライバーでは、主に USB PHY 関連のレジスタを操作するために使用される重要な構造 rockchip_usb2phy_cfg があります。 Inosilicon USB 2.0 PHY 用の新しい SoC サポートを追加すると、メインジョブは対応する rkxxxx_phy_cfgs 構造を追加します。

<!-- en PDF p.45; unit 226 -->

```text
struct rockchip_usb2phy_cfg {
        unsigned int    reg;
        unsigned int    num_ports;
        int (*phy_tuning)(struct rockchip_usb2phy *);
        struct usb2phy_reg      clkout_ctl;
        const struct rockchip_usb2phy_port_cfg  port_cfgs[USB2PHY_NUM_PORTS];
        const struct rockchip_chg_det_reg       chg_det;
};
```

<!-- en PDF p.45; unit 227 -->

rockchip_usb2phy_cfg構造の構成メンバーは、GRFモジュールのUSB PHYのオフセットアドレスを次のように記述します。 このアドレスは、DTS USB 2.0 PHY の対応する正規のアトラスブットと同じです。 目的は、DTS PHYとドライバーのPHYの設定に一致することです。 num_ports: USB PHY でサポートされているポートの数を定義します。 例えば、OTGポートとホストポートがサポートされている場合は、num_ports は2です。 phy_tuning:USB PHY信号の調節のために、増加の事前emphasisおよび増加信号広さ使用される。 clkout_ctl:USB PHYの480MHz出力クロックを制御します。 port_cfgs:USB PHYポートの構成を登録します。 chg_det: 充電検出に関連する構成を登録します。

<!-- en PDF p.46; unit 228 -->

4. USB 2.0 PHY 状態機械 USB 2.0 PHY ドライバーは、異なる状態のマシンを処理するために使用される 3 つの作品があります: rockchip_chg_detect_work: OTG ポートデバイスモードの充電検出機能; rockchip_usb2phy_otg_sm_work: OTG ポートの接続状況を検出し、 PHY を入力/終了まで制御します。 rockchip_usb2phy_sm_work: ホストポートの接続状況を検出し、 PHY を入出力/終了に制御します。ドライバで停止します。 dev_dbgのログは、デバイス接続と切断中に状態の機械の回転を簡単に表示できるように、重要な場所に追加されました。

<!-- en PDF p.46; unit 229 -->

5. USB 2.0 PHY ドライバー開発例(RK3399 USB 3.0 PHY ドライバ) RK3399 は、2つの独立したUSB 2.0 PHYをサポートしています。 各 PHY は 1 つの OTG 港および 1 つのホストの港と構成します。 OTG ポートは、Type-C USB 3.0 PHY の USB3.0 OTG コントローラーで、フル機能 Type-C として構成します。 ホストポートは、USB2.0ホストコントローラに使用されます。 詳細なrk3399_phy_cfgs構造コードは以下の通りです。port_cfgsのレジスタは、主にPHYモードサスペンション制御、VBUSレベルのステータス検出、OTG IDレベルステータス検出、DP/DMラインレベルステータス検出などに使用されます。 各メンバーの特定機能の説明については、ドライバーの構成員のメモを参照してください。

<!-- en PDF p.46; unit 230 -->

```text
static const struct rockchip_usb2phy_cfg rk3399_phy_cfgs[] = {
        {
                .reg            = 0xe450,
                .num_ports      = 2,
                .phy_tuning     = rk3399_usb2phy_tuning,
                .clkout_ctl     = { 0xe450, 4, 4, 1, 0 },
                .port_cfgs      = {
                        [USB2PHY_PORT_OTG] = {
                                .phy_sus = { 0xe454, 8, 0, 0x052, 0x1d1 },
                                .bvalid_det_en  = { 0xe3c0, 3, 3, 0, 1 },
                                .bvalid_det_st  = { 0xe3e0, 3, 3, 0, 1 },
                                .bvalid_det_clr = { 0xe3d0, 3, 3, 0, 1 },
                                .bypass_dm_en   = { 0xe450, 2, 2, 0, 1 },
                                .bypass_sel     = { 0xe450, 3, 3, 0, 1 },
                                .idfall_det_en  = { 0xe3c0, 5, 5, 0, 1 },
                                .idfall_det_st  = { 0xe3e0, 5, 5, 0, 1 },
                                .idfall_det_clr = { 0xe3d0, 5, 5, 0, 1 },
                                .idrise_det_en  = { 0xe3c0, 4, 4, 0, 1 },
                                .idrise_det_st  = { 0xe3e0, 4, 4, 0, 1 },
                                .idrise_det_clr = { 0xe3d0, 4, 4, 0, 1 },
                                .ls_det_en      = { 0xe3c0, 2, 2, 0, 1 },
                                .ls_det_st      = { 0xe3e0, 2, 2, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 2, 2, 0, 1 },
                                .utmi_avalid    = { 0xe2ac, 7, 7, 0, 1 },
                                .utmi_bvalid    = { 0xe2ac, 12, 12, 0, 1 },
                                .utmi_iddig     = { 0xe2ac, 8, 8, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 14, 13, 0, 1 },
                                .vbus_det_en    = { 0x449c, 15, 15, 1, 0 },
                },
                [USB2PHY_PORT_HOST] = {
                        .phy_sus        = { 0xe458, 1, 0, 0x2, 0x1 },
                        .ls_det_en      = { 0xe3c0, 6, 6, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 6, 6, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 6, 6, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 22, 21, 0, 1 },
                        .utmi_hstdet    = { 0xe2ac, 23, 23, 0, 1 }
                }
        },
        .chg_det = {
                .opmode         = { 0xe454, 3, 0, 5, 1 },
                .cp_det         = { 0xe2ac, 2, 2, 0, 1 },
                .dcp_det        = { 0xe2ac, 1, 1, 0, 1 },
                .dp_det         = { 0xe2ac, 0, 0, 0, 1 },
                .idm_sink_en    = { 0xe450, 8, 8, 0, 1 },
                .idp_sink_en    = { 0xe450, 7, 7, 0, 1 },
                .idp_src_en     = { 0xe450, 9, 9, 0, 1 },
                .rdm_pdwn_en    = { 0xe450, 10, 10, 0, 1 },
                .vdm_src_en     = { 0xe450, 12, 12, 0, 1 },
                .vdp_src_en     = { 0xe450, 11, 11, 0, 1 },
        },
},
{
        .reg            = 0xe460,
        .num_ports      = 2,
        .phy_tuning     = rk3399_usb2phy_tuning,
        .clkout_ctl     = { 0xe460, 4, 4, 1, 0 },
        .port_cfgs      = {
                [USB2PHY_PORT_OTG] = {
                        .phy_sus = { 0xe464, 8, 0, 0x052, 0x1d1 },
                        .bvalid_det_en  = { 0xe3c0, 8, 8, 0, 1 },
                        .bvalid_det_st  = { 0xe3e0, 8, 8, 0, 1 },
                        .bvalid_det_clr = { 0xe3d0, 8, 8, 0, 1 },
                        .idfall_det_en  = { 0xe3c0, 10, 10, 0, 1 },
                        .idfall_det_st  = { 0xe3e0, 10, 10, 0, 1 },
                        .idfall_det_clr = { 0xe3d0, 10, 10, 0, 1 },
                        .idrise_det_en  = { 0xe3c0, 9, 9, 0, 1 },
                        .idrise_det_st  = { 0xe3e0, 9, 9, 0, 1 },
                        .idrise_det_clr = { 0xe3d0, 9, 9, 0, 1 },
                        .ls_det_en      = { 0xe3c0, 7, 7, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 7, 7, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 7, 7, 0, 1 },
                        .utmi_avalid    = { 0xe2ac, 10, 10, 0, 1 },
                        .utmi_bvalid    = { 0xe2ac, 16, 16, 0, 1 },
                        .utmi_iddig     = { 0xe2ac, 11, 11, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 18, 17, 0, 1 },
                        .vbus_det_en    = { 0x451c, 15, 15, 1, 0 },
                },
                [USB2PHY_PORT_HOST] = {
                        .phy_sus        = { 0xe468, 1, 0, 0x2, 0x1 },
                        .ls_det_en      = { 0xe3c0, 11, 11, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 11, 11, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 11, 11, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 26, 25, 0, 1 },
                                .utmi_hstdet    = { 0xe2ac, 27, 27, 0, 1 }
                        }
                },
                .chg_det = {
                        .opmode         = { 0xe464, 3, 0, 5, 1 },
                        .cp_det         = { 0xe2ac, 5, 5, 0, 1 },
                        .dcp_det        = { 0xe2ac, 4, 4, 0, 1 },
                        .dp_det         = { 0xe2ac, 3, 3, 0, 1 },
                        .idm_sink_en    = { 0xe460, 8, 8, 0, 1 },
                        .idp_sink_en    = { 0xe460, 7, 7, 0, 1 },
                        .idp_src_en     = { 0xe460, 9, 9, 0, 1 },
                        .rdm_pdwn_en    = { 0xe460, 10, 10, 0, 1 },
                        .vdm_src_en     = { 0xe460, 12, 12, 0, 1 },
                        .vdp_src_en     = { 0xe460, 11, 11, 0, 1 },
                },
        },
        { /* sentinel */ }
};
```

<!-- en PDF p.48; unit 233 -->

6. USB 2.0 PHYのデバッグ インターフェイス

<!-- en PDF p.48; unit 234 -->

```text
/sys/devices/platform/[u2phy dev name] # ls
driver          extcon   of_node  phy   subsystem
driver_override modalias otg_mode power uevent
```

<!-- en PDF p.48; unit 235 -->

とりあえず otg_mode 「ノードは、ソフトウェアでOTG Device/Hostモードを切り替えるために使用されます。また、OTG IDレベルのステータスには影響しません。 例えば、フォースホストモード echo ホスト > /sys/devices/platform/[u2phy dev name]/ otg_mode フォースデバイスモード echo周辺機器 > /sys/devices/platform/[u2phy dev名]/ otg_mode フォースotgモード echo otg > /sys/devices/platform/[u2phy dev name]/ otg_mode 同時に、ノードはLinux-3.10の古い順と互換性があります。つまり、強制ホストモード echo 1 > /sys/devices/platform/[u2phy dev name]/ otg_mode フォースデバイスモード echo 2 > /sys/devices/platform/[u2phy dev name]/ otg_mode フォースotgモード echo 0 > /sys/devices/platform/[u2phy dev name]/ otg_mode

<!-- en PDF p.49; unit 236 -->

注:

<!-- en PDF p.49; unit 237 -->

1. [U2phy dev name] は、USB 2.0 PHY のフルパスで、SoC に対応した特定の PHY ノード名に変更する必要があります。

<!-- en PDF p.49; unit 238 -->

2. RV1126/RV1109 USB OTGは力モードのための付加的な操作を必要とします。 RV1126/RV1109 USB OTG 力ホストモード echo の接続解除 > /sys/class/udc/ffd00000.dwc3/soft_connect (disconnect usb 装置を) echo ホスト > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode RV1126/RV1109 USB OTG 力 装置モード 周辺機器 > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode echo 接続 > /sys/class/udc/ffd00000.dwc3/soft_connect (USBデバイスを接続) RV1126/RV1109 USB OTG 力 OTG モード echo otg > / sys/devices/platform/ff4c0000.usb2-phy/otg_mode echo 接続 > /sys/class/udc/ffd00000.dwc3/soft_connect (usbデバイスを接続して下さい)

<!-- en PDF p.49; unit 239 -->

#### 5.2.2 USB 3.0 PHY ドライバー {#522-usb-30-phy-drivers}

<!-- en PDF p.49; unit 240 -->

Rockchip SoCs は主に USB 3.0 PHY IP の 3 つのタイプ C PHY IP、Innosilicon USB 3.0 PHY IP および Inosilicon USB 3.0 CombPhy IP の 3 つのタイプ C PHIP を使用します。 これらの3つのIPは異なるハードウェア設計を持っているので、USB PHYドライバを分離する必要があります。 注意: 3つのUSB 3.0 PHY IPは、SuperSpeedをサポートするため、USB 2.0 PHYと組み合わせて使用して、USB 3.0プロトコルを完全にサポートする必要があります(HighSpeed / FullSpeed / LowSpeedをサポート)。 3つの異なるUSB 3.0 PHY IPドライバは、以下に簡単に記述されています。

<!-- en PDF p.49; unit 241 -->

1. Type-C PHY ドライバー Type-C USB 3.0 PHY ドライバーコード drivers/phy/rockchip/phy-rockchip-typec.c Type-C USB 3.0 PHY ドライバー例(RK3399 Type-C PHY) Type-C PHY は、USB 3.0 SuperSpeed PHY と DisplayPort Transmit PHY の組合せです。 Type-C USB 3.0 PHY の特長についてご確認下さい。 Type-C PHY ドライバーのプローブ機能では、それぞれ「dp-port」の rockchip_dp_phy_ops と「usb3-port」の rockchip_usb3_phy_ops が作成されます。つまり、power_on や power_off などの USB 3.0 PHY および DP PHY の動作機能は独立して、それぞれに影響を与えません。 Type-C PHY ドライバーは、次の 4 つの作業モードをサポートすることができます。USB 3.0 のみ: Type-C から Type-A USB 3.0 アダプター ケーブルへの USB 3.0 モードのみで動作します。DP のみ: DP ケーブルを接続するなどの DP モードでのみ動作します。USB 3.0 + DP 2 レーン: サポート USB 3.0 と DP 2 レーンは、Type- C ドングルを接続するなど、同時に動作します。

<!-- en PDF p.50; unit 242 -->

USB 2.0 + DP 4レーン:USB 2.0とDP 4レーンを同時にサポートし、Type-C VRヘッドセットを接続するなど、同時に動作します。上記の4つの作業モードをサポートするためには、Type-C PHYは、インサートされたタイプCケーブルの種類を検出するために、CCチップ(FUSB302チップが推奨されます)と組み合わせる必要があります。 CCチップは、extcon通知メカニズムを使用してType-C PHYにメッセージを送ります。 重要なUSB 3.0 phy_ops:rockchip_usb3_phy_power_on:USB 3.0コントローラーがType-C USB 3.0 PHYに電力を供給するために使用される。 rockchip_usb3_phy_power_off:タイプC USB 3.0 PHYを電源遮断するためにUSB 3.0のコントローラーのために使用される。 USB 3.0 の他の重要な機能: tcphy_cfg_usb3_to_usb2_only: USB 3.0 を強制するのに使用されてUSB 2.0 だけ働かせます。 tcphy_cfg_usb3_pll: USB 3.0 用の PHY PLL の設定。

<!-- en PDF p.50; unit 243 -->

2. Inosilicon USB 3.0 PHY ドライバー インノシリコン USB 3.0 PHY ドライバー コード drivers/phy/rockchip/phy-rockchip-inno-usb3.c インノシリコン USB 3.0 PHY ドライバー例 (RK3328 USB 3.0 PHY). RK3328 USB 3.0 PHYはUSB 3.0 PHYとUSB 2.0 PHYの組合せです。 USB3.0 PHYのいくつかの主要な特徴は次のとおりです:サポート5.0Gb/sシリアルデータ伝送速度は8ビットを利用します、 16ビットまたは32ビットの並列インターフェースでUSB SuperSpeedデータを送信および受信できます。 デバイスデザイナーのデータとクロック回復によって見られるように、高速コンポーネントの統合を単一の機能ブロックにすることができます USB SuperSpeedバスホールディングレジスタのシリアルストリームからステージ送信し、データサポート直接分離制御を受信する コンプライアンスパターン8b / 10bエンコード/デコードとエラー表示 周辺切断を検出できません 周辺切断 接続 USB 3.0 PHYドライバには2つの特別な機能があります: USB 2.0 PHY と USB 3.0 PHY の動作機能は、他の USB 3.0 PHY とは異なり、2 つの PHY はハードウェアに依存していますが)同時に実装されます。 ドライバーでは、USB 2.0 PHYとUSBのインデックスとして「U3PHY_TYPE_UTMI」と「U3PHY_TYPE_PIPE」が使われています。

<!-- en PDF p.50; unit 244 -->

それぞれ3.0 PHY。 詳しくは、ドライバコードの次の機能を参照してください。 rockchip_u3phy_port_init (): USB 2.0ポートとUSB 3.0ポートを初期化します。 rockchip_u3phy_power_on (): クロックをオンにして、USB 2.0 PHYをノーマルモードに設定し、P0状態を入力するUSB 3.0 PHYを設定します。 rockchip_u3phy_power_off (): モードを中断するUSB 2.0 PHYを設定し、P3状態を入力するUSB 3.0 PHYを設定し、クロックをオフにしてPHYの全体的な電力消費量を保存します。

<!-- en PDF p.51; unit 245 -->

USB 3.0 PHYを解決するためには、周辺機器の接続状態を検出できません。特別な機能は、他のUSB 3.0 PHYと異なる追加されました。 詳しくは、ドライバーの次の機能を参照してください。 rockchip_u3phy_on_disconnect(): USB HUBコアドライバーがリンクステートの状態の変化を検出することで周辺機器が切断されたことを判断した場合、PHYが登録された通知機能からソフトな切断操作を完了します。 rockchip_u3phy_on_shutdown (): この機能は、DWC3コントローラーのドライバー呼び出しに提供され、その役割は、ソフトな切断プロセス中にUSB3 PHYをリセットすることです。 rockchip_u3phy_on_init (): この機能は、DWC3コントローラーのドライバー呼び出しに提供されます。 その役割は、ソフトな切断プロセスの最後にUSB 3.0 PHYのリセット信号を解放することです。 Inosilicon USB 3.0 PHY は、USB 2.0 でのみ動作するように PHY を強制するソフトウェアコマンドをサポートしています。コマンドは USB 3.0 PHY を USB 2.0 に構成します。モード echo u2> /sys/kernel/debug/[phy name]/u3phy_mode コマンドは、USB 3.0 と USB 2.0 モード (ドライバーの初期化後) の両方をサポートする USB 3.0 PHY を構成します。 echo u3> /sys/kernel/debug/[phy] 名前]/u3phy_mode Note: [物理名]は、SoCに対応した特定のPHYノード名に修正する必要があります。

<!-- en PDF p.51; unit 246 -->

3. Inosilicom USB 3.0 CombPhy ドライバー インノシリコン USB 3.0 CombPhy ドライバー コード drivers/phy/rockchip/phy-rockchip-inno-combphy.c インノシリコン USB 3.0 CombPhy ドライバー例 (RK1808 USB 3.0 コンボフィー) RK1808 USB 3.0 コンボフィーは、USB 3.0 SuperSpeed PHY と PCIe PHY の組み合わせであり、 USB 3.0 PHY と PCIe PHY は同時に動作しません。 ドライバーでは、PHYインターフェイス機能rockchip_combphy_xlate()がUSB 3.0コントローラードライバとPCIeドライバに登録され、コントローラーで必要なタイプで動作するようにUSB 3.0 CombPHYを設定しています。 USB 3.0 を使用している場合は、USB 3.0 コントローラー DTS の phys 属性を USB 3.0 に設定します。

<!-- en PDF p.51; unit 247 -->

```text
phys = <&u2phy_otg>, <&combphy PHY_TYPE_USB3>;
phy-names = "usb2-phy", "usb3-phy";
```

<!-- en PDF p.51; unit 248 -->

PCIe を使用している場合は、PCIe コントローラー DTS の phys 属性を 設定します。

<!-- en PDF p.51; unit 249 -->

```text
phys = <&combphy PHY_TYPE_PCIE>;
phy-names = "pcie-phy";
```

<!-- en PDF p.51; unit 250 -->

USB 3.0 PHY では、SuperSpeed のみ対応しており、USB 2.0 PHY OTG ポートでフル機能の USB 3.0/2.0/1.1/1.0 として構成できます。 USB3.0 CombPhyのいくつかの重要な特徴は次のとおりです。

<!-- en PDF p.52; unit 251 -->

5.0Gb/sのシリアル・データ伝送速度は8ビットを利用します、 16ビットまたは32ビットの並列インターフェースでUSB SuperSpeedデータを送信および受信できます。 デバイスデザイナーのデータとクロック回復から見たように、高速コンポーネントの統合を単一の機能ブロックにすることができます USB SuperSpeedバスホールディングレジスタのシリアルストリームからステージ送信し、データサポート直接分離制御を受信する コンプライアンスパターン8b / 10bエンコード/デコードとエラー表示 重要なUSB 3.0 PHYとPCIe PHYのマルチプレックスphy_ops: rockchip_combphy_init: PHY 参照の時計を準備して下さい、 PHY のタイプおよび init PHY のリジットスター rockchip_combphy_exit: 非プレパレ PHY の参照の時計 rockchip_combphy_power_on: USB 3.0 のコントローラーのために使用される PHY のブロック rockchip_combphy_power_off: USB 3.0 のコントローラーのために使用される USB 3.0 PHY のブロックを電源遮断する USB 3.0 の PHY のブロックを出力するために使用して下さい: rk1808_combphy_low_power_control: システムの深い眠りに入るとき USB 3.0 PHY のための低い電力制御のために使用される u3phy_mode_store/u3phy_mode_show: sysfsの「u3phy_mode」経由でUSB 3.0で動作するように使用しました。 USB 2.0 と USB 2.0/3.0 モードを切り替えるときに xHCI を再インストールする必要があります。 xHCI を再入力するために、sysfs の "otg_mode" ノードを使用して、xHCI HCD を削除/追加します。

<!-- en PDF p.52; unit 252 -->

```text
#1. Default is USB 3.0 OTG mode, config to USB 2.0 only mode
   echo u2 > /sys/devices/platform/[u3phy dev name]/u3phy_mode
   echo host > /sys/devices/platform/[u2phy dev name]/otg_mode

#2. Default is USB 3.0 Host mode, config to USB 2.0 only mode
   echo otg > /sys/devices/platform/[u2phy dev name]/otg_mode
   echo u2 > /sys/devices/platform/[u3phy dev name]/u3phy_mode
   echo host > /sys/devices/platform/[u2phy dev name]/otg_mode

#3. Default is USB 2.0 only Host mode, config to USB 3.0 mode
   echo otg > /sys/devices/platform/[u2phy dev name]/otg_mode
   echo u3 > /sys/devices/platform/[u3phy dev name]/u3phy_mode
   echo host > /sys/devices/platform/[u2phy dev name]/otg_mode
```

<!-- en PDF p.52; unit 253 -->

Note: [u3phy dev name] と [u2phy dev name] は、SoC に対応する特定の PHY ノード名に変更する必要があります。USB のデフォルトモードは、DWC3 コントローラーの DTS の属性 "dr_mode" で決定されます。

<!-- en PDF p.53; unit 254 -->

### 5.3 USB コントローラーのドライバー {#53-usb-controller-drivers}

<!-- en PDF p.53; unit 255 -->

#### 5.3.1 USB 2.0 OTG ドライバー {#531-usb-20-otg-driver}

<!-- en PDF p.53; unit 256 -->

5.3.1.1 USB 2.0 OTGドライバフレームワーク

<!-- en PDF p.53; unit 257 -->

USB 2.0 OTG は DWC2 コントローラーを使用します。 以下は、システムレベルのブロック図を図5-2に示します。 DWC2 コントローラーは AHB マスター インターフェイスおよび AHB のスレーブ インターフェイスを備えています。 これは、DWC2 コントローラーが内部 DMA を内蔵しているため、AHB バスで USB FIFO とメモリ間でデータを移動します。 同時に、図の緑色の箱はハードウェアIPオプション機能です。 Rockchip SoC の DWC2 コントローラーは外部 DMA 機能および endp_multi_proc_interrupt をサポートしていません。 USB PHY との通信のためのインターフェイスプロトコルは UTMI + です。

<!-- en PDF p.53; unit 258 -->

![英語版テクニカルフィギュア PDF p.53](/docs/rockchip-linux-usb/assets/en-p053-figure-01.webp)

<!-- en PDF p.53; unit 259 -->

図5-2 DWC2コントローラーシステムレベルのブロック図 下記の図5-3は、DWC2コントローラの割込み処理階層を示しています。 数値から、DWC2はデバイス割込み/ホスト割込み/OTG割込みをサポートすることがわかります。 これら3つの割り込みタイプには、サブ割り込みも含まれます。 チップの割込み処理モジュールに、全割込み信号を通した全ての割込みが接続されます。

<!-- en PDF p.54; unit 260 -->

![英語版のテクニカルフィギュア、PDF p.54](/assets/localized/figures/en/fae42477e2abd8c5501a.webp)

<!-- en PDF p.54; unit 261 -->

図5-3 DWC2コントローラーの中断レベル

<!-- en PDF p.54; unit 262 -->

5.3.1.2 USB 2.0 OTGドライバの概要

<!-- en PDF p.54; unit 263 -->

1. USB 2.0 OTG コントローラーのドライバーコード Rockchip プラットフォームには 2 つのセットの DWC2 コントローラーのドライバーがあります: dwc2 のドライバーおよび dwc_otg_310 のドライバー dwc2 のドライバー: (ほとんどの SoCs のために使用される) ドライバー/usb/dwc2/* dwc_otg_310 のドライバー: (Legacy のドライバー、 RK3288/RK3368 のドライバー/usb/dwc_otg_310/*のためにだけ使用されて

<!-- en PDF p.54; unit 264 -->

2. USB 2.0 OTG コントローラーのドライバー コード構造の説明 Linux-4.19 と newer カーネルを考慮して、すべてのチップの DWC2 コントローラーは古い dwc_otg_310 ドライバーではなく dwc2 ドライバーを使用しており、このドキュメントは dwc2 ドライバーに焦点を合わせています。

<!-- en PDF p.55; unit 265 -->

USB OTG 2.0は、デバイスとホスト機能の両方をサポートし、USB2.0仕様にOTG補足を完全に適合させ、高速(480Mbps)、フルスピード(12Mbps)、低速(1.5Mbps)転送をサポートするデュアルロールデバイスコントローラです。 dwc2 ドライバー コードの構造は次のとおりです。

<!-- en PDF p.55; unit 266 -->

```text
~/src/android_Q/kernel/drivers/usb/dwc2$ tree .
├── core.c (dwc2 core reset, configure core param and other general operations)
├── core.h
├── core_intr.c (dwc2 general interrupt events, including otg intr, id intr, wakeup intr,
etc.)
├── debugfs.c (dwc2 debug interface, such as printing register information)
├── debug.h
├── gadget.c (all tasks related to dwc2 gadget mode, such as gadget initialization, gadget
interrupt event)
├── hcd.c (dwc2 host mode related tasks and core init, phy init, device/host mode switching)
├── hcd_ddma.c (dwc2 descriptor DMA related tasks)
├── hcd.h
├── hcd_intr.c (handling of all interrupt events in dwc2 host mode)
├── hcd_queue.c (dwc2 host mode transmission queue processing)
├── hw.h
├── Kconfig
├── Makefile
├── pci.c (initialization of pci bus interface, Rockchip dwc2 uses AHB bus)
└── platform.c (implement dwc2 probe, initialize dwc2 lowlevel hw resources according to
core_params configuration of different chips)
```

<!-- en PDF p.55; unit 267 -->

5.3.1.3 USB 2.0 OTG Debugインターフェイス

<!-- en PDF p.55; unit 268 -->

DWC2のドライバーのDebugインターフェイス例(RK3328 SoC):

<!-- en PDF p.55; unit 269 -->

```text
rk3328_box:/sys/kernel/debug/ff580000.usb # ls
ep0   ep2out ep4out ep6out ep8in  ep9in  fifo    state
ep1in ep3in  ep5in  ep7in  ep8out ep9out regdump testmode
```

<!-- en PDF p.55; unit 270 -->

ep*in/out: 与えられたエンドポイントの状態を表示します(利用可能な各バージョンに1つが登録されます)。 fifo: FIFO情報を全体的に fifo とすべての周期伝送 FIFO に表示します。 state: ハードウェアの全体的な状態とシステムに利用可能なエンドポイントのそれぞれに関する一般的な情報を表示します。 regdump: コアの値をレジスタします。 testmode: 現在の usb テストモードを修正します。 DWC_OTG_310のドライバーのDebugインターフェイス例(RK3288 SoC):

<!-- en PDF p.56; unit 271 -->

```text
rk3288:/sys/devices/platform/ff580000.usb # ls
busconnected  fr_interval gsnpsid   modalias       regoffset     uevent
buspower      gadget      guid      mode           regvalue      usb5
bussuspend    ggpio       gusbcfg   mode_ch_tim_en remote_wakeup wr_reg_test
devspeed      gnptxfsiz   hcd_frrem pools          spramdump
disconnect_us gotgctl     hcddump   power          subsystem
driver        gpvndctl    hprt0     rd_reg_test    test_sq
enumspeed     grxfsiz     hptxfsiz  regdump        udc

rk3328_box:/sys/devices/platform/ff580000.usb/driver # ls
bind       dwc_otg_conn_en force_usb_mode uevent vbus_status
debuglevel ff580000.usb    op_state       unbind versio
```

<!-- en PDF p.56; unit 272 -->

busconnected: コア制御ステータス登録をゲットまたはセットします。 fr_interval: 読み込まれると、HFIRフレームインターバルの値が表示されます。 書き込み時に、実行時にHFIRレジスタを動的にリロードします。 アプリケーションは、ホストポートコントロールとステータスレジスタ(HPRT.PrtEnaPort)のポート有効ビットがセットされた後にのみ、このレジスタに値を書き込むことができます。 gsnpsid: Synopsys ID Regester の値を取得します。 regoffset:レジスタオフセットを次のレジスタアクセスに設定します。 バスパワー:バスの電源状態を取得するか、または1 - オン)を設定します。 guid: Gets またはユーザー ID ID の値をセットします。 登録。 regvalue: regoffset 属性のオフセットでレジスタの値を取得またはセットします。 bussuspend: USB バスを中断します。 ggpio: 一般目的 IO レジスタの 16 ビットの下の値を取得するか、16 ビットをセットします。 gusbcfg: Core USB Configuration Register をゲットまたはセットします。 mode_ch_tim_en: このビットは、ホストコアを有効にまたは無効にするために使用される 、200 PHYクロックサイクルをResumeの最後に待機して、SspendまたはLPM後にPHYにオプモード信号を変更します。 remote_wakeup: 読み込まれると、リモート・ウェイクアップの状態が表示されます。 書き込み時に、ホストのリモート・ウェイクアップを開始します。 ビット0が1で、リモート・ウェイクアップが有効になっていると、デバイス制御レジスタのリモート・ウェイクアップ信号処理ビットが1ミリ秒に設定されます。 wr_reg_test: GNPTXFSIZ の登録に何度も入力する時間を表示(出力は、登録回数が書かれている)。 devspeed: DCFG レジスタでデバイス速度の設定を取得または設定します。 gnptxfsiz: 取得するか、非周期的な送信サイズ登録を設定してください。 spramdump: コアレジスタの内容をダンプします。 disconnect_us: 読み込まれると、disconnect_device_usの状態が表示されます。 書き込み時に、100usのソフトな接続を引き起こすdisconnect_usを設定します。 動作のデバイスモードのみ適用。 getgctl: コア制御ステータスレジスタを取得します。 hcddump: 現在のHCD状態をダンプします。

<!-- en PDF p.57; unit 273 -->

gpvndctl: PHY Vendor Control Register を取得します。 hprt0: Host Port Control と Status Register で値を取得またはセットします。 rd_reg_test: GNPTXFSIZ の登録回数を何度も読み込むために必要な時間を表示します(出力は、レジスタが読み込まれる回数を示しています)。 test_sq: ユーザの制御装置test_sq属性の使用を取得または設定します。enumspeed: デバイス列挙速度を取得します。 grxfsiz: 受信FIFOサイズのレジスタを取得またはセットします。 hptxfsiz: ホスト周期限トランミットFIFOの値を取得します。regdump: コアレジスタの内容をダンプします。 dwc_otg_conn_en: デバイスのモードでPCに接続可能または無効にします。 force_usb_mode:コアの強制作業モード(0 - ノーマル、1 - ホスト、2 - デバイス)。 vbus_status: VBUSの電圧を取得します。 デバッグレベル: ドライバーのデバッグレベルを取得またはセットします。 op_state: 操作状態を取得または設定します。, トランスレーション中に (a_host>>a_peripherial と b_device=>b_host) これは、コアに一致しないかもしれませんが、ソフトウェアはトランジションを決定することを可能にします. バージョン: ドライババージョンを取得します。.

<!-- en PDF p.57; unit 274 -->

#### 5.3.2 USB 2.0ホストドライバ {#532-usb-20-host-driver}

<!-- en PDF p.57; unit 275 -->

5.3.2.1 USB 2.0 ホスト コントローラーフレームワーク

<!-- en PDF p.57; unit 276 -->

USB 2.0 ホスト コントローラーは USB 2.0 EHCI のコントローラーおよび USB 1.1 OHCI のコントローラーで構成されます。 図5-4の緑色箱は、ハードウェアIPオプション機能です。 Rockchip SoC の USB 2.0 ホスト コントローラーは EHCI コントローラーおよび OHCI のコントローラーとして構成され、UTMI + インターフェイスによって USB PHY と通信します。 EHCIとOHCIの両方が内部DMAを使用して、AHBバスでシステムメモリにアクセスします。 EHCIは、高速伝送取引の処理を担当しており、フルスピードとロースピード伝送取引の処理を担当しています。

<!-- en PDF p.58; unit 277 -->

![英語版テクニカルフィギュア PDF p.58](/docs/rockchip-linux-usb/assets/en-p058-figure-01.webp)

<!-- en PDF p.58; unit 278 -->

図 5-4 EHCI および OHCI コントローラ システムレベルのブロック図

<!-- en PDF p.58; unit 279 -->

5.3.2.2 USB 2.0 ホストドライバーの概要

<!-- en PDF p.58; unit 280 -->

1. USB 2.0 ホストドライバコードドライバ/usb/host/ehci* (USB 2.0 ホストドライバー)ドライバ/usb/host/ohci* (USB 1.1/1.0 ホストドライバー)

<!-- en PDF p.58; unit 281 -->

2. USB 2.0 ホストのドライバー コード構造の説明 ehci ドライバー コード構造は次の通りです: 他の ehci ドライバー ファイルがリストされていない他の ehci ドライバー ファイルが異なるベンダーによって実装されているプラットフォーム ehci ドライバー, などの ehci- exynos.c. RockchipのEHCIコントローラ設計は、標準のEHCIコントローラ仕様に準拠しているため、一般的なプラットフォームのeciドライバ「ehci-platform.c」が使用されています。

<!-- en PDF p.59; unit 282 -->

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ehci-dbg.c (ehci debugfs debugging interface, such as printing ehci register
information)
├── ehci.h
├── ehci-hcd.c (Initialization of ehci controller, interrupt event processing, urb queue
management, etc.)
├── ehci-hub.c (control and status query of ehci root hub, bus suspend/resume)
├── ehci-mem.c (allocation and initialization of ehci mem, allocation and initialization of
qtd/qh resources)
├── ehci-pci.c (Initialization of pci bus interface, Rockchip ehci uses AHB bus, does not
use this driver)
├── ehci-platform.c (ehci universal platform driver, implement ehci probe, register ehci hcd
with usb bus, enable ehci controller)
├── ehci-q.c (processing of ehci qtd/qh transmission queue)
├── ehci-sched.c (cyclic transmission scheduling processing of ehci interrupt, iso, split
iso)
├── ehci-sysfs.c (ehci sysfs debugging interface, display companion controller, display
uframe_periodic_max)
├── ehci-timer.c (task processing related to ehci timer)
```

<!-- en PDF p.59; unit 283 -->

重要なEHCIの構造:

<!-- en PDF p.59; unit 284 -->

```text
static const struct hc_driver ehci_hc_driver = {
    .description =      hcd_name,
    .product_desc =     "EHCI Host Controller",
    .hcd_priv_size =    sizeof(struct ehci_hcd),
    /*
     * generic hardware linkage
     */
    .irq =          ehci_irq,
    .flags =        HCD_MEMORY | HCD_USB2 | HCD_BH,
    /*
     * basic lifecycle operations
     */
    .reset =        ehci_setup,
    .start =        ehci_run,
    .stop =         ehci_stop,
    .shutdown =     ehci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      ehci_urb_enqueue,
    .urb_dequeue =      ehci_urb_dequeue,
    .endpoint_disable = ehci_endpoint_disable,
    .endpoint_reset =   ehci_endpoint_reset,
    .clear_tt_buffer_complete = ehci_clear_tt_buffer_complete,
    /*
     * scheduling support
     */
    .get_frame_number = ehci_get_frame,
    /*
     * root hub support
     */
    .hub_status_data =  ehci_hub_status_data,
    .hub_control =      ehci_hub_control,
    .bus_suspend =      ehci_bus_suspend,
    .bus_resume =       ehci_bus_resume,
    .relinquish_port =  ehci_relinquish_port,
    .port_handed_over = ehci_port_handed_over,
    /*
     * device support
     */
    .free_dev =     ehci_remove_device,
};
```

<!-- en PDF p.60; unit 286 -->

ochiドライバーコードの構造は次のとおりです。 記載されていない他のohciドライバファイルは、ohci- exynos.cなどの異なるベンダーによって実装されたプラットフォームohciドライバです。 RockchipのOHCIコントローラ設計は、標準OHCIコントローラ仕様に準拠しているため、一般的なプラットフォームohciドライバ「ohci-platform.c」が使用されています。

<!-- en PDF p.60; unit 287 -->

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ohci-dbg.c (ohci debugfs debugging interface, such as printing ohci register
information)
├── ohci.h
├── ohci-hcd.c (initialization of ohci controller, interrupt event processing, urb queue
management, etc.)
├── ohci-hub.c (control and status query of ohci root hub, bus suspend/resume)
├── ohci-mem.c (allocation and initialization of ohci mem, allocation and initialization of
td/ed resources)
├── ohci-pci.c (Initialization of pci bus interface, Rockchip ohci uses AHB bus, does not
use this driver file)
├── ohci-platform.c (ohci universal platform driver, implement ohci probe, register ohci hcd
with usb bus, enable ohci controller)
├── ohci-q.c (handling of ohci td/ed transmission queue)
```

<!-- en PDF p.60; unit 288 -->

重要なOHCIの構造:

<!-- en PDF p.60; unit 289 -->

```text
static const struct hc_driver ohci_hc_driver = {
    .description =          hcd_name,
    .product_desc =         "OHCI Host Controller",
    .hcd_priv_size =        sizeof(struct ohci_hcd),
    /*
     * generic hardware linkage
    */
    .irq =                  ohci_irq,
    .flags =                HCD_MEMORY | HCD_USB11,
    /*
    * basic lifecycle operations
    */
    .reset =                ohci_setup,
    .start =                ohci_start,
    .stop =                 ohci_stop,
    .shutdown =             ohci_shutdown,
    /*
     * managing i/o requests and associated device resources
    */
    .urb_enqueue =          ohci_urb_enqueue,
    .urb_dequeue =          ohci_urb_dequeue,
    .endpoint_disable =     ohci_endpoint_disable,
    /*
    * scheduling support
    */
    .get_frame_number =     ohci_get_frame,
    /*
    * root hub support
    */
    .hub_status_data =      ohci_hub_status_data,
    .hub_control =          ohci_hub_control,
#ifdef CONFIG_PM
    .bus_suspend =          ohci_bus_suspend,
    .bus_resume =           ohci_bus_resume,
#endif
    .start_port_reset = ohci_start_port_reset,
};
```

<!-- en PDF p.61; unit 291 -->

5.3.2.3 USB 2.0 ホスト Debug インターフェイス

<!-- en PDF p.61; unit 292 -->

例(RK3399 USB 2.0 EHCI/OHCI) EHCI ドライバーデバッグインターフェース(CONFIG_DYNAMIC_DEBUG を有効にするために必要)

<!-- en PDF p.61; unit 293 -->

```text
rk3399_box:/sys/kernel/debug/usb/ehci/fe380000.usb # ls
async bandwidth periodic registers

rk3399:/sys/devices/platform/fe380000.usb # ls
companion driver_override of_node power     uevent              usb5
driver    modalias        pools   subsystem uframe_periodic_max usbmon
```

<!-- en PDF p.61; unit 294 -->

async: Async Schedule のスナップショットをダンプします。 帯域幅: HS 帯域幅表をダンプします。 周期: 定期スケジュールのスナップショットをダンプします。 レジスタ: ダンプ機能レジスタ、インタールプパラムと操作レジスタ。 仲間: EHCI のコンパニオンコントローラー情報 uframe_periodic_max: EHCI 定期通信用の最大の使用可能なマイクロフレーム帯域幅を表示し、デフォルトは 100 (単位: microseconds) です。 最大125秒のマイクロ秒に設定可能

<!-- en PDF p.62; unit 295 -->

OHCI ドライバーデバッグインターフェース(CONFIG_DYNAMIC_DEBUG を有効にするために必要)

<!-- en PDF p.62; unit 296 -->

```text
rk3399_box:/sys/kernel/debug/usb/ohci/fe3a0000.usb # ls
async periodic registers
```

<!-- en PDF p.62; unit 297 -->

async: ディスプレイコントロールとバルクリストを一緒に表示し、単純性周期のために:定期スケジュール(およびロード)のスナップショットをダンプします。 ダンプドライバー情報、その後、Specオーダーで登録し、他のレジスタはフレームタイミングに影響します

<!-- en PDF p.62; unit 298 -->

#### 5.3.3 USB 3.0 OTG ドライバー {#533-usb-30-otg-driver}

<!-- en PDF p.62; unit 299 -->

5.3.3.1 USB 3.0 OTG コントローラーフレームワーク

<!-- en PDF p.62; unit 300 -->

USB 3.0 OTGのコントローラーはDWC3のコントローラー、次図5-5で示されるようにです。

<!-- en PDF p.62; unit 301 -->

![英語版テクニカルフィギュア PDF p.62](/docs/rockchip-linux-usb/assets/en-p062-figure-01.webp)

<!-- en PDF p.62; unit 302 -->

図5-5 DWC3コントローラーシステムレベルのブロック図USB 3.0 OTGコントローラーは、xHCI USB 3.0ホストコントローラと統合したSynopsys DesignWareコアUSB 3.0コントローラーです。 それは静的なホスト、静的な装置、USB2.0/3.0 OTG A装置またはB装置として機能できます 入力IDのステータスを USB2.0 PHY か DFP/UFP/Data ロール スワップ USB TypeC 仕様で定義しました。 ホストとデバイス間でのデータを高速/高速/フルスピード/低速/低速のホストまたはデバイスとして伝送することができます。 USB3.0 コントローラーの特徴は次のとおりです:サポート USB 3.0/2.0/1.1/1.0 の議定書

<!-- en PDF p.63; unit 303 -->

統合されたxHCIのホスト・コントローラーだけRDモード(duleロール)は支えられます、 OTGモードは、デバイスとホスト機能が同時に使用できないサポートされていません。 USB2.0 ポートと USB3.0 ホストのポートは、同時に独立して使用することができます USB2.0 ポートと USB3.0 デバイスポートは、DMAモードのみがサポートされると同時に独立して使用することはできません。 スレーブモードは、システムメモリ(Sram/Dram)xHCIを標準USB3.0ホストコントローラ、PC USB 3.0インターフェイスで要求しません。 と、強制USB2.0のみモードに対応できます。

<!-- en PDF p.63; unit 304 -->

5.3.3.2 USB 3.0 OTGドライバの概要

<!-- en PDF p.63; unit 305 -->

1. USB 3.0 OTG ドライバー コード ドライバー/usb/dwc3/* (USB 3.0 OTG グローバルコアと周辺ドライバ) ドライバー/usb/host/xhci* (USB 3.0 ホスト ドライバー)

<!-- en PDF p.63; unit 306 -->

2. USB 3.0 OTG ドライバー コード構造の説明 Linux-4.19 USB DWC3 コントローラー ドライバーは Linux-4.4 と比較して大幅にアップグレードされていますが、コードファイル構造は基本的に同じままです。 違いは主に反映されます: Linux-4.19 は、デュルルートモードの動的切り替えのための drd.c ドライバーファイルを追加しました。 Linux-4.19 は dwc3-rockchip.c ファイルを削除し、代わりに汎用ドライバ dwc3-of-simple.c を使用します。 Linux-4.19 はまだ dwc3-rockchip-inno.c を保持します。これは RK3328/RK3228H チップに専念しています。 Linux-4.19 DWC3 と xHCI のドライバコード構造は次の通りです:

<!-- en PDF p.63; unit 307 -->

```text
~/src/kernel-4.19/drivers/usb/dwc3$ tree .
├── core.c (implementation of dwc3 core probe, allocate various resources, initialize
controller, PM runtime management)
├── core.h
├── debugfs.c (implementation of dwc3 debugfs debug interface)
├── debug.h
├── drd.c (dwc3 drd/otg mode dynamic switching processing)
├── dwc3-of-simple.c (dwc3 universal platform driver, realize the first level
dwc3_of_simple_probe of dwc3, and call the second level dwc3_probe of dwc3 core through
of_platform_populate)
├── dwc3-pci.c (Initialization of pci bus interface, Rockchip dwc3 uses AXI bus, does not
use this driver file)
├── dwc3-rockchip-inno.c (glue layer for RK3328/RK3228H, increase the realization of
disconnect work)
├── ep0.c (task processing of dwc3 gadget ep0)
├── gadget.c (dwc3 gadget endpoint task processing except ep0, interrupt entry function
implementation)
├── gadget.h
├── host.c (dwc3 host resource allocation, and call xhci_plat_probe of xHCI through
platform_device_add)
├── io.h
├── Kconfig
├── Makefile
├── trace.c (Dwc3 trace implementation, Linux-based trace interface)
├── trace.h
└── ulpi.c (code implementation of ulpi phy interface, Rockchip dwc3 does not use ulpi)

~/src/kernel-4.19/drivers/usb/host$ tree
├── xhci.c (initialize xhci_hc_driver, start xHCI controller, manage urb queue, etc.)
├── xhci-dbg.c (realize debug function for printing log)
├── xhci-dbgcap.c (xHCI hardware module debug capability function is not supported by
Rockchip)
├── xhci-dbgcap.h
├── xhci-debugfs.c (xHCI debugfs debugging interface)
├── xhci-debugfs.h
├── xhci-ext-caps.c (xHCI extended capability function implementation, not supported by
Rockchip)
├── xhci-ext-caps.h
├── xhci.h
├── xhci-hub.c (xHCI root hub control and status query, bus suspend/resume)
├── xhci-mem.c (xHCI mem management, including allocation, initialization, release and other
operations)
├── xhci-pci.c (Initialization of pci bus interface, Rockchip xHCI uses AXI bus, does not
use this driver file)
├── xhci-plat.c (xHCI universal platform driver, implement xhci_plat_probe, Rockchip uses
this driver)
├── xhci-plat.h
├── xhci-ring.c (management of xHCI transfer/command/event ring)
├── xhci-trace.c (xHCI trace implementation, Linux-based trace interface)
└── xhci-trace.h
```

<!-- en PDF p.64; unit 309 -->

重要なガジェットの構造:

<!-- en PDF p.64; unit 310 -->

```text
static const struct usb_gadget_ops dwc3_gadget_ops = {
    .get_frame      = dwc3_gadget_get_frame,
    .wakeup         = dwc3_gadget_wakeup,
    .set_selfpowered    = dwc3_gadget_set_selfpowered,
    .pullup         = dwc3_gadget_pullup,
    .udc_start      = dwc3_gadget_start,
    .udc_stop       = dwc3_gadget_stop,
};
```

<!-- en PDF p.64; unit 311 -->

重要なホストの構造:

<!-- en PDF p.64; unit 312 -->

```text
static const struct hc_driver xhci_hc_driver = {
    .description =      "xhci-hcd",
    .product_desc =     "xHCI Host Controller",
    .hcd_priv_size =    sizeof(struct xhci_hcd *),
    /*
     * generic hardware linkage
     */
    .irq =          xhci_irq,
    .flags =        HCD_MEMORY | HCD_USB3 | HCD_SHARED,
    /*
     * basic lifecycle operations
     */
    .reset =        NULL, /* set in xhci_init_driver() */
    .start =        xhci_run,
    .stop =         xhci_stop,
    .shutdown =     xhci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      xhci_urb_enqueue,
    .urb_dequeue =      xhci_urb_dequeue,
    .alloc_dev =        xhci_alloc_dev,
    .free_dev =     xhci_free_dev,
    .alloc_streams =    xhci_alloc_streams,
    .free_streams =     xhci_free_streams,
    .add_endpoint =     xhci_add_endpoint,
    .drop_endpoint =    xhci_drop_endpoint,
    .endpoint_reset =   xhci_endpoint_reset,
    .check_bandwidth =  xhci_check_bandwidth,
    .reset_bandwidth =  xhci_reset_bandwidth,
    .address_device =   xhci_address_device,
    .enable_device =    xhci_enable_device,
    .update_hub_device =    xhci_update_hub_device,
    .reset_device =     xhci_discover_or_reset_device,
    /*
     * scheduling support
     */
    .get_frame_number = xhci_get_frame,
    /*
     * root hub support
     */
    .hub_control =      xhci_hub_control,
    .hub_status_data =  xhci_hub_status_data,
    .bus_suspend =      xhci_bus_suspend,
    .bus_resume =       xhci_bus_resume,
    /*
     * call back when device connected and addressed
     */
    .update_device =        xhci_update_device,
    .set_usb2_hw_lpm =  xhci_set_usb2_hardware_lpm,
    .enable_usb3_lpm_timeout =  xhci_enable_usb3_lpm_timeout,
    .disable_usb3_lpm_timeout = xhci_disable_usb3_lpm_timeout,
    .find_raw_port_number = xhci_find_raw_port_number,
};
```

<!-- en PDF p.66; unit 314 -->

5.3.3.3 USB 3.0 OTG Debugインターフェイス

<!-- en PDF p.66; unit 315 -->

例(Linux-4.19 RK3399 USB 3.0 OTG0)

<!-- en PDF p.66; unit 316 -->

```text
console:/sys/kernel/debug/fe800000.dwc3 # ls
ep0in  ep1in  ep2in  ep3in  ep4in  ep5in  ep6out     lsp_dump regdump
ep0out ep1out ep2out ep3out ep4out ep5out link_state mode     testmode

console:/sys/kernel/debug/fe800000.dwc3/ep0in # ls
descriptor_fetch_queue rx_info_queue    trb_ring
event_queue            rx_request_queue tx_fifo_queue
rx_fifo_queue          transfer_type    tx_request_queue

console:/sys/kernel/debug/usb/xhci/xhci-hcd.0.auto # ls
command-ring ports          reg-ext-legsup:00   reg-op
devices      reg-cap        reg-ext-protocol:00 reg-runtime
event-ring   reg-ext-dbc:00 reg-ext-protocol:01
```

<!-- en PDF p.66; unit 317 -->

共通のデバッグノード: モード: dr_mode testmode を読み込み、保存します。: 設定 DWC3 目図テストのための高速テスト モードに入るため link_state : リンク状態の読み込みまたは保存のregdump: ダンプレジスタ DWC3 ep*in/out: EP デバッグファイルのディレクトリ descriptor_fetch_queue : EPの利用可能なDestcFetchQスペースをダンプ rx_info_queue : EPの利用可能なRXInfoQスペースをダンプ trb_ring : EPのTRBプールをダンプ event_queue : EPの利用可能なイベントQスペースをダンプ rx_request_queue : EPの利用可能なRxReqQスペースをダンプ tx_fifo_queue : EPの有利なTxFIFOスペースをダンプ rx_fifo_queue : EPの利用可能なRxFIFOスペースをダンプ transfer_type : EPの転送タイプを印刷する tx_request_queue : EPコマンドリングの有形TxReqQスペースをダンプ:ステータス情報を出力 xHCI コマンドリングイベントリング:ステータス情報を印刷する xHCI イベントリング reg-op: プリント xHCI ステータス情報を登録する USB 3.0 OTGトレースポイント

<!-- en PDF p.67; unit 318 -->

sys/kernel/debug/tracing/events/xhci-hcd sys/kernel/debug/tracing/events/dwc3 詳しくは、以下を参照してください。: sys/kernel/debug/tracing/README USB 3.0 OTG スイッチ コマンド 機能: ソフトウェア メソッドを通して、OTG を ホスト モードまたはデバイス モードで動作させる USB ハードウェア回路の影響を受けずに。 Linux-4.4 USB 3.0 OTG スイッチコマンド Linux-4.4 古いコマンド (RK3399 にのみ使用):

<!-- en PDF p.67; unit 319 -->

```text
#RK3399 Type-C0 USB OTG switch command
#1.Force host mode
  echo host > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
#2.Force peripheral mode
  echo peripheral > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
```

<!-- en PDF p.67; unit 320 -->

Linux-4.4 コマンド (RK3399/RK1808 専用)

<!-- en PDF p.67; unit 321 -->

```text
#RK3399 Type-C0 USB OTG switch command
#1.Force host mode
  echo host > sys/devices/platform/usb0/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb0/dwc3_mode

#RK1808 USB OTG switch command
#1.Force host mode
  echo host > sys/devices/platform/usb/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb/dwc3_mode
```

<!-- en PDF p.67; unit 322 -->

Linux-4.19 USB 3.0 OTG スイッチコマンド (DWC3 コントローラーですべての SoC に使用されます)

<!-- en PDF p.67; unit 323 -->

```text
#RK3399 Type-C0 USB OTG switch command
#1.Force host mode
  echo host > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-
phy@e450/otg_mode

#For other SoCs, the method is similar, just search for the "otg_mode" node under the
sys/devices/platform path, and then set the node.
```

<!-- en PDF p.68; unit 324 -->

Linux-5.10 USB 3.0 OTGスイッチコマンド(DWC3コントローラーですべてのSOCに使用されます)

<!-- en PDF p.68; unit 325 -->

```text
#RK3588 Type-C0 USB OTG switch command
#Method1. [Legacy] use usb phy node
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode

#Method2.[New] use usb controller node
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fc000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fc000000.usb/mode

#For other SoCs, the method is similar, just search for the "otg_mode" or "mode" node under
the sys path, and then set the node.
```

<!-- en PDF p.68; unit 326 -->

### 5.4 USB GPIOのドライバーおよびソフトウェア処理の流れ {#54-usb-gpio-driver-and-software-processing-flow}

<!-- en PDF p.68; unit 327 -->

Linux は USB GPIO ドライバーをサポートしています。

<!-- en PDF p.68; unit 328 -->

1. usb-conn-gpio ドライバードキュメンテーション/devicetree/bindings/connector/usb-connector.yaml drivers/usb/common/usb-conn-gpio.c これは、vbus/id GPIO 割込みを管理し、USB Device/Host モードを usb_role_switch で設定し、SDP 充電ロール通知機能をサポートしています。

<!-- en PDF p.68; unit 329 -->

2. extcon-usb-gpio ドライバー Documentation/devicetree/bindings/extcon/extcon-usb-gpio.txt drivers/extcon/extcon-usb-gpio.c は、vbus/id GPIO の割込みを管理し、extcon イベントを通じて EXTCON_USB/EXTCON_USB_HOST 状態を設定します。

<!-- en PDF p.68; unit 330 -->

3. phy-gpio-vbus-usbドライバdrivers/usb/phy/phy-gpio-vbus-usb.c vbusレギュレータを管理し、vbus状態に基づいてusbガジェット接続(usb_gadget_vbus_connect/usb_gadget_vbus_disconnect)を管理します。 Rockchip SDK は、extcon-usb-gpio.c ドライバーを使用して、extcon イベントを通じて USB2 PHY とコントローラーとやり取りし、USB デバイスホットプラグ検出と OTG モード切り替えを完了します。

<!-- en PDF p.69; unit 331 -->

#### 5.4.1 USB VBUSDET GPIOソフトウェア処理フロー {#541-usb-vbusdet-gpio-software-processing-flow}

<!-- en PDF p.69; unit 332 -->

RK3506G EVB1の設計に基づいて、USB VBUSDET GPIOハードウェア回路設計を参照して、トランジスタは、入力VBUSとVBUSDET GPIOを入力したUSBインターフェイス間で追加され、入力VBUSレベルを反転します。 USBデバイスのホットプラグのソフトウェア処理フローは以下の通りです。

<!-- en PDF p.69; unit 333 -->

1. PCへのUSB接続:VBUSの移行は低レベルから高レベルへ -->GPIO割込みを実行 -->GPIO割込みハンドラー機能を実行し、GPIOが低レベルであることを確認してください -->USB2 PHYドライバにextconメッセージを送信 -->GRFバライドシグナルハイを設定するためにrockchip_usb2phy_usb_bvalid_enable()を呼び出す --> valid上昇割り込みをトリガー --> rockchip_usb2phy_bvalid_irq割込みハンドラ関数を実行します。 呼び出しotg_sm_work --> 充電検知を実行し、再開の物理操作を実行します --> プルアップDPと列挙を開始します。

<!-- en PDF p.69; unit 334 -->

2. PCからのUSBの接続:VBUSは高から低レベルへの移行 --> トリガーGPIOの割込みハンドラー機能を実行し、GPIOが高レベルであることを確認してください --> USB2 PHYドライバにextconメッセージを送信する --> GRFの残留信号を低(同時的に制御するためにrockchip_usb2phy_usb_bvalid_enable()を呼び出す また、DWC2コントローラー装置切断の中断をトリガーします --> otg_sm_workはGRFの残余登録状態を投票し、低気流信号を検出します -->は、生理学的な操作を中断します。

<!-- en diagram text units 335–348: transcribed in flow appendix -->

![オリジナルフロー、最後に編集可能な転写、PDF p.70](/docs/rockchip-linux-usb/assets/en-p070-flow.webp)

![オリジナルフロー、最後に編集可能な転写、PDF p.71](/docs/rockchip-linux-usb/assets/en-p071-flow.webp)

<!-- en PDF p.71; unit 349 -->

#### 5.4.2 USB OTG_ID GPIOソフトウェア処理の流れ {#542-usb-otg_id-gpio-software-processing-flow}

<!-- en PDF p.71; unit 350 -->

1. OTGケーブルインサート: デフォルト高レベルから低レベルへのID変更 --> トリガー GPIO割込み --> 実行 GPIO割込み処理機能、チェック ID が低レベル --> USB2 PHYドライバにextconメッセージを送信 --> GRF IDDIGレジスタを低に設定 --> トリガー DWC2コントローラ ID割込み --> OTGホストモードの初期化を実行します。

<!-- en PDF p.71; unit 351 -->

2. OTGケーブル除去:低レベルから高レベルへのID変更 --> GPIO割込みをトリガー --> 実行する GPIO割込み処理機能、チェックIDは高レベル --> USB2 PHYドライバにextconメッセージを送信する - > GRF IDDIGレジスタを高に設定 --> "DWC2コントローラID割込み"をトリガー --> OTGデバイスモードの初期化を実行します。

<!-- en diagram text units 352–362: transcribed in flow appendix -->

![オリジナルフロー、最後に編集可能な転写、PDF p.72](/docs/rockchip-linux-usb/assets/en-p072-flow.webp)

![オリジナルフロー、最後に編集可能な転写、PDF p.73](/docs/rockchip-linux-usb/assets/en-p073-flow.webp)

<!-- en PDF p.74; unit 363 -->

## 6. .. アンドロイドUSBガジェットの設定 {#6-android-usb-gadget-configuration}

<!-- en PDF p.74; unit 364 -->

### 6.1 USBガジェットコンフィグフレームワーク {#61-usb-gadget-configfs-framework}

<!-- en PDF p.74; unit 365 -->

Linux-3.11 以降、USB ガジェットは Configfs のフレームワークで設定され、Gadget ディレクトリにある android.c ファイルがカーネルから削除されました。 Configfsフレームワークをサポートするデバイスクラスドライバーは、ディレクトリドライバ/usb/gadget/function に移動します。 Android ConfigFSガジェットの使用方法に関する手順については、Linuxのドキュメントを参照してください。 Documentation/ABI/testing/configfs-usb-gadget-xxxx.txt Documentation/filesystems/configfs/configfs.txt Documentation/usb/gadget_configfs.txt Documentation/usb/gadget-testing.txtカーネルUSBガジェットコンフィグインターフェイスTIZEN USB https://wiki.linaro.org/LMG/Kernel/AndroidConfigFSGadgets

<!-- en PDF p.74; unit 366 -->

### 6.2 USBガジェット構成ファイル {#62-usb-gadget-configuration-file}

<!-- en PDF p.74; unit 367 -->

Android の USB 関連のスクリプトには、以下が含まれます。

<!-- en PDF p.74; unit 368 -->

```text
init.usb.rc
init.usb.configfs.rc
init.rk30board.usb.rc
fstab.rk30board.bootmode.emmc
```

<!-- en PDF p.74; unit 369 -->

1. init.usb.rc: Android標準RCファイル、必要性の変更はありません。

<!-- en PDF p.74; unit 370 -->

2. fstab.rk30board.bootmode.emmc: Androidのfstabファイル、sdcardとusbストレージのマウントパスを構成するために使用されます。 Rockchipプラットフォームでは、Vold はワイルドカードを使用して、USB マウントパスを自動的に検索および一致させることができます。

<!-- en PDF p.74; unit 371 -->

```text
# for USB 2.0
/devices/platform/*.usb*         auto vfat defaults     voldmanaged=usb:auto
# for USB 3.0
/devices/platform/usb@*/*.dwc3*    auto vfat defaults     voldmanaged=usb:auto
```

<!-- en PDF p.75; unit 372 -->

3. init.rk30board.usb.rc と init.usb.configfs.rc: usb 関数の設定に使用されます。

<!-- en PDF p.75; unit 373 -->

```text
on boot
    mkdir /dev/usb-ffs 0770 shell shell
    mkdir /dev/usb-ffs/adb 0770 shell shell
    mount configfs none /config
    mkdir /config/usb_gadget/g1 0770 shell shell
    write /config/usb_gadget/g1/idVendor 0x2207
    write /config/usb_gadget/g1/bcdDevice 0x0310
    write /config/usb_gadget/g1/bcdUSB 0x0200
    mkdir /config/usb_gadget/g1/strings/0x409 0770
    write /config/usb_gadget/g1/strings/0x409/serialnumber ${ro.serialno}
    write /config/usb_gadget/g1/strings/0x409/manufacturer ${ro.product.manufacturer}
    write /config/usb_gadget/g1/strings/0x409/product ${ro.product.model}
    mkdir /config/usb_gadget/g1/functions/accessory.gs2
    mkdir /config/usb_gadget/g1/functions/audio_source.gs3
    mkdir /config/usb_gadget/g1/functions/ffs.adb
    mkdir /config/usb_gadget/g1/functions/mtp.gs0
    mkdir /config/usb_gadget/g1/functions/ptp.gs1
    mkdir /config/usb_gadget/g1/functions/rndis.gs4
    write /config/usb_gadget/g1/functions/rndis.gs4/wceis 1
    mkdir /config/usb_gadget/g1/functions/midi.gs5
    mkdir /config/usb_gadget/g1/configs/b.1 0770 shell shell
    mkdir /config/usb_gadget/g1/configs/b.1/strings/0x409 0770 shell shell
    write /config/usb_gadget/g1/os_desc/b_vendor_code 0x1
    write /config/usb_gadget/g1/os_desc/qw_sign "MSFT100"
    write /config/usb_gadget/g1/configs/b.1/MaxPower 500
    symlink /config/usb_gadget/g1/configs/b.1 /config/usb_gadget/g1/os_desc/b.1
    mount functionfs adb /dev/usb-ffs/adb uid=2000,gid=2000
    setprop sys.usb.configfs 1
    setprop sys.usb.controller "fe800000.dwc3"

on property:sys.usb.config=none && property:sys.usb.configfs=1
    write /config/usb_gadget/g1/os_desc/use 0
    setprop sys.usb.ffs.ready 0

on property:init.svc.adbd=stopped
    setprop sys.usb.ffs.ready 0

on property:sys.usb.config=mtp && property:sys.usb.configfs=1
    write /config/usb_gadget/g1/functions/mtp.gs0/os_desc/interface.MTP/compatible_id "MTP"
    write /config/usb_gadget/g1/os_desc/use 1
    write /config/usb_gadget/g1/idProduct 0x0001

on property:sys.usb.config=mtp,adb && property:sys.usb.configfs=1
    write /config/usb_gadget/g1/functions/mtp.gs0/os_desc/interface.MTP/compatible_id "MTP"
    write /config/usb_gadget/g1/os_desc/use 1
    write /config/usb_gadget/g1/idProduct 0x0011
```

<!-- en PDF p.76; unit 374 -->

シリアル番号、メーカー、製品の3つの属性は、Androidアプリケーションレイヤーによって動的に構成されます。 シリアル番号が正常に設定されていない場合、ADB が利用できなくなる可能性があります。 「setprop sys.usb.controller」 は、Gadget の対応する USB コントローラーを有効にするために使用されます。 RK3399 では、両方の OTG コントローラーが USB Gadget の機能をサポートできる 2 つの OTG コントローラーがあります。 しかし、USB Gadgetドライバの現在のアーキテクチャは1つのUSBコントローラーのみをサポートするため、デフォルトでType-C0をUSBガジェット機能として設定するRK3399 Android SDKなどの実際の製品要件に応じて、対応するUSBコントローラーを設定する必要があります。

<!-- en PDF p.76; unit 375 -->

```text
setprop sys.usb.controller "fe800000.usb"
```

<!-- en PDF p.76; unit 376 -->

注: カーネル USB ガジェットフレームワークは、同時に 1 つの USB ガジェットのみをサポートしています。 RK3399は2つのタイプC USB 3.0 OTGのコントローラー(タイプC0およびタイプC1)を支えます。 Type-C1 USB 3.0 を Type-C0 の代わりに USB Gadget として使用したい場合は、2 つの設定を変更します。

<!-- en PDF p.76; unit 377 -->

1. init.rk30board.usb.rc の "fe800000.usb" ではなく Type-C1 コントローラー名 "fe900000.usb" を使用します。

<!-- en PDF p.76; unit 378 -->

```text
setprop sys.usb.controller "fe900000.usb"
```

<!-- en PDF p.76; unit 379 -->

2. ノードusbdrd_dwc3_1でdr_mode = "otg" を設定。

<!-- en PDF p.76; unit 380 -->

```text
&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* Configure Type-C1 USB Controller to OTG mode */
        extcon = <&fusb1>; /* Note: extcon should be configured according to actual
hardware */
};
```

<!-- en PDF p.76; unit 381 -->

### 6.3 USB VIDおよびPID構成 {#63-usb-vid-and-pid-configuration}

<!-- en PDF p.76; unit 382 -->

USB VID と PID の設定は、以下の原則に従う必要があります。VID は 0x2207 (USB-IF によって承認) PID は製品要件に従って定義できますが、上位 8 ビットは、Massrom/Loader USB PID VID と PID の競合を避けるために 0 でなければなりません。アクセサリの PID は、Google USB-IF が VID が各ベンダーに一意であることを規定するように構成する必要があります。 と、同じVIDは、一般的にAndoridプラットフォームで使用されている異なるベンダーVIDおよびPIDに対して承認することはできません。

<!-- en PDF p.77; unit 383 -->

| USB機能 | VID | PID |
| --- | --- | --- |
| MTP | 0x2207 | 0x0001 |
| PTP | 0x2207 | 0x0002 |
| RNDIS | 0x2207 | 0x0003 |
| MIDI | 0x2207 | 0x0004 |
| UVC | 0x2207 | 0x0005 |
| ADB | 0x2207 | 0x0006 |
| MTP,ADB | 0x2207 | 0x0011 |
| PTP,ADB | 0x2207 | 0x0012 |
| RNDIS,ADB | 0x2207 | 0x0013 |
| MIDI,ADB | 0x2207 | 0x0014 |
| UVC,ADB | 0x2207 | 0x0015 |
| ACCESSORY | 0x18d1 | 0x18d1 |
| ACCESSORY,ADB | 0x18d1 | 0x2d01 |

<!-- en PDF p.77; unit 384 -->

### 6.4 USBガジェットデバグインターフェイス {#64-usb-gadget-debug-interface}

<!-- en PDF p.77; unit 385 -->

Configfs Configure Interface The カーネルは、USB Gadgets のキー構成情報を表示するデバイスノードを提供します。

<!-- en PDF p.77; unit 386 -->

```text
root@rk3399:/config/usb_gadget/g1 # ls
UDC          bDeviceProtocol bMaxPacketSize0 bcdUSB  functions idVendor strings
bDeviceClass bDeviceSubClass bcdDevice       configs idProduct os_desc
```

<!-- en PDF p.77; unit 387 -->

UDC(USBデバイスコントローラー)にバインドしなければならないガジェットを有効にするために、Documentation/usb/gadget_configfs.txtを参照してください。

<!-- en PDF p.77; unit 388 -->

```text
echo <udc name> > UDC
#where <udc name> is one of those found in /sys/class/udc/*
```

<!-- en PDF p.77; unit 389 -->

例:RK3399 の結合されたタイプC0 USB装置コントラーは UDC に

<!-- en PDF p.78; unit 390 -->

```text
echo fe800000.dwc3 > config/usb_gadget/g1/UDC
```

<!-- en PDF p.78; unit 391 -->

USBデバイスコントローラーをアンバインド

<!-- en PDF p.78; unit 392 -->

```text
echo none > config/usb_gadget/g1/UDC
```

<!-- en PDF p.78; unit 393 -->

USBデバイス接続ステータスの表示

<!-- en PDF p.78; unit 394 -->

```text
rk3399:/sys/class/udc/fe800000.dwc3 # ls
a_alt_hnp_support device          is_selfpowered srp
a_hnp_support     function        maximum_speed  state
b_hnp_enable      is_a_peripheral power          subsystem
current_speed     is_otg          soft_connect   uevent

rk3399:/sys/class/android_usb/android0 # ls
f_audio_source f_midi power state subsystem uevent
```

<!-- en PDF p.79; unit 395 -->

## 7. . USB の共通のデバッグ方法およびコマンド {#7-usb-common-debug-methods-and-commands}

<!-- en PDF p.79; unit 396 -->

### 7.1 USB共通デバッグ方法 {#71-usb-common-debug-methods}

<!-- en PDF p.79; unit 397 -->

1. 一般的なUSBデバッグ機器とソフトウェアは、マルチメーター:USB VBUS、OTG_ID、USB PHY電源などの簡単な電圧テスト用。 帯域幅のオシロスコープ: USB の目図、USB 充満検出および手掛り信号、USB VBUS の電圧崩壊、等の信号の質を測定するのに使用される。 USBプロトコルアナライザ:USB通信プロトコルフローを解析し、ホストの問題やデバイス問題かどうかを確認します。 Windowsツール:BusHoundソフトウェアはUSBバスパケットをつかむために使用されます。 USBデバイスの詳細な記述子情報を表示するには、Usbviewソフトウェアが使用されます。 Linuxツール: usbmon は USB バス パケットをつかむためのツールです。 vusb-analyzer グラフィカル ツールは usbmon によってキャプチャされたデータを解析するために使われます。 lsusb コマンドは、USB デバイスの詳細な記述子情報を表示するために使用されます。 詳細は、Documentation/usb/usbmon.txt USBデバッグとプロファイリングテクニックを参照してください。

<!-- en PDF p.79; unit 398 -->

2. ホストの一般的なUSB DebugインターフェイスSysfsエントリ: /sys/bus/usb/* (システムによってサポートされているUSBデバイスとドライバを参照) ホストのDebugfsエントリ: /sys/kernel/debug/usb/devices(USBバスのすべてのUSBデバイス情報を参照) /sys/kernel/debug/*.dwc3(DWC3コントローラデバッグインターフェース) /sys/kernel/debug/usb/usb/devices(USBバス上のすべてのUSBデバイス情報を参照) /sys/kernel/debug/*.dwc3(Zコントローラデバッダインタフェース) (USBMon パケットキャプチャツール) /sys/kernel/debug/usb/xhci (xHCI コントローラデバッハインターフェイス) /sys/kernel/debug/usb/uvcvideo (UVCデバイスデバッグインターフェース) コントローラーのデバッグ: USB 2.0 OTG Debug インターフェイス、USB 2.0 ホスト Debug インターフェイスを参照してください。 USB 3.0 OTG Debug インターフェイス トレース USB gadget/dwc3/xHCI: /sys/kernel/debug/tracing/events/gadget (Trace Gadget Driver は、デバイスコントローラードライバーとやり取り) /sys/kernel/debug/tracing/events/dwc3 (trace DWC3 コントローラ 伝送プロセス) /sys/kernel/debug/tracing/events/xhci-hcd (Trace xHCIのコントローラーの伝達プロセス) プリント usbのホストのuvcのログ: echo 0xffff>/sys/module/uvcvideo/parameters/trace プリント usbのdevioのドライバーのログ: echo 1>/sys/module/usbcore/parameters/usbfs_snoop

<!-- en PDF p.80; unit 399 -->

### 7.2 USB 共通コマンド {#72-usb-common-commands}

<!-- en PDF p.80; unit 400 -->

この章では、主に2.0 OTGスイッチコマンド、USB 3.0 OTGスイッチコマンド、USB 3.0フォースUSB 2.0のみコマンドとUSBアイダイアグラムテストコマンドを含むRockchip USBドライバUSBの特定のコマンドについて説明します。 USB 2.0 OTGスイッチコマンド 機能:ソフトウェア方式により、USB 2.0 OTGをホストモードまたはデバイスモードに強制的にONG IDレベルの影響を受けずに動作させます。 USB 2.0 OTGスイッチコマンドは、USB 2.0 PHYドライバのUSB 2.0 PHYデバッグインターフェースの説明を参照してください。 USB 3.0 OTGスイッチコマンド 機能:ソフトウェア方式により、USB 3.0 OTGをホストモードまたはデバイスモードに強制的にONG IDレベルやType-Cインタフェースの影響を受けずに動作させます。 USB 3.0 OTGスイッチコマンドは、USB 3.0 OTG DebugインターフェイスのUSB 3.0 OTGスイッチコマンドの説明を参照してください。 USB 3.0 力 USB 2.0 だけ コマンド 機能: USB 3.0 ホスト コントローラーおよび PHY を USB 2.0 で動作させるモード。 USB 3.0 力 USB 2.0 は、USB 3.0 PHY ドライバーのみのコマンドで動作します。 USB の目図のテスト コマンド 機能: USB 3.0/2.0 コントローラーをテスト モードに置きます。 USB の目図テスト コマンドについては、ドキュメントを参照してください。: "Rockchip_Developer_Guide_USB_SQ_Test_CN"

<!-- en PDF p.80; unit 401 -->

### 7.3 USB低電力機構を無効化する方法 {#73-methods-to-disable-usb-low-power-mechanism}

<!-- en PDF p.80; unit 402 -->

USBモジュールの動的ランタイム電力消費を制御するためには、RockchipSDKプラットフォームは、USB自動サスペンドと呼ばれる低電力機構をネイティブにサポートします。 USBが接続されていない場合やデータ転送がない場合、USBコントローラーとPHYが自動的に停止モードに入り、消費電力を削減します。 USB ホストとデバイスの両方が USB プロトコルのオートサスペンドに付着し、動作を再開する必要がある、正しく機能する USB 低電力メカニズムに注意することが重要です。 USB通信の安定性と互換性に重点を置いた場合、USB低電力機構の乱れを考慮してください。

<!-- en PDF p.80; unit 403 -->

#### 7.3.1 USBホストおよび周辺機器のオートサスペンド機能を無効にする {#731-disable-the-auto-suspend-feature-of-usb-host-and-peripherals}

<!-- en PDF p.80; unit 404 -->

適当な規模:すべてのUSBのホストのコントローラー(DWC2/DWC3-xHCI/EHCI/OHCI)、すべての外的なUSBハブ、特定のUSBのカメラ。 TIPS: オートサスペンドの互換性の問題をデバッグするとき、問題のトラブルシューティングを迅速にするために、次のコマンドを使用して、すべてのUSB自動サスペンド機能を動的に無効化できます。 i の場合 $(/sys -name control &#124; grep usb);echo on $i;echo "echo on > $i";done;

<!-- en PDF p.81; unit 405 -->

すべてのUSBコントローラーとすべてのUSBハブ周辺機器の無効なオートサスペンド ノート: この方法は、USBカメラメソッドのオートサスペンド機能を無効にすることはできません。 CMDLINEでusbcore.autosuspend=-1を追加 たとえば、RK3588 Linux-5.10をとります。

<!-- en PDF p.81; unit 406 -->

```text
arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
chosen: chosen {
        bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0
irqchip.gicv3_pseudo_nmi=0 rcupdate.rcu_expedited=1 rcu_nocbs=all
usbcore.autosuspend=-1";
};
```

<!-- en PDF p.81; unit 407 -->

方法2. ドライバーのusb_autosuspend_delayを変更します。 Linux-5.10を例に示します。

<!-- en PDF p.81; unit 408 -->

```text
diff --git a/drivers/usb/core/usb.c b/drivers/usb/core/usb.c
index 3500e3c94c4b..3a90d3a92c0a 100644
--- a/drivers/usb/core/usb.c
+++ b/drivers/usb/core/usb.c
@@ -63,7 +63,7 @@ EXPORT_SYMBOL_GPL(usb_disabled);

 #ifdef CONFIG_PM
 /* Default delay value, in seconds */
-static int usb_autosuspend_delay = CONFIG_USB_AUTOSUSPEND_DELAY;
+static int usb_autosuspend_delay = -1;
 module_param_named(autosuspend, usb_autosuspend_delay, int, 0644);
 MODULE_PARM_DESC(autosuspend, "default autosuspend delay");
```

<!-- en PDF p.81; unit 409 -->

特定のUSB HUB周辺機器のオートサスペンドを無効にする方法:特定のUSBハブをhub_id_table[]に追加し、id->driver_info = HUB_QUIRK_DISABLE_AUTOSUSPENDの例: CYPRESS CY7C65632 USB HUB(VID = 0x04b4、PID = 0x6570)のオートサスペンド機能を無効にします

<!-- en PDF p.81; unit 410 -->

```text
diff --git a/drivers/usb/core/hub.c b/drivers/usb/core/hub.c
index fc7d6cdacf16..df8e69e60aaf 100644
--- a/drivers/usb/core/hub.c
+++ b/drivers/usb/core/hub.c
@@ -41,6 +41,8 @@
 #define USB_VENDOR_GENESYS_LOGIC               0x05e3
 #define USB_VENDOR_SMSC                                0x0424
 #define USB_PRODUCT_USB5534B                   0x5534
+#define USB_VENDOR_CYPRESS                     0x04b4
+#define USB_PRODUCT_CY7C65632                  0x6570
 #define HUB_QUIRK_CHECK_PORT_AUTOSUSPEND       0x01
 #define HUB_QUIRK_DISABLE_AUTOSUSPEND          0x02

@@ -5697,6 +5699,11 @@ static const struct usb_device_id hub_id_table[] = {
       .idProduct = USB_PRODUCT_USB5534B,
       .bInterfaceClass = USB_CLASS_HUB,
       .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
+    { .match_flags = USB_DEVICE_ID_MATCH_VENDOR
+                   | USB_DEVICE_ID_MATCH_PRODUCT,
+      .idVendor = USB_VENDOR_CYPRESS,
+      .idProduct = USB_PRODUCT_CY7C65632,
+      .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
```

<!-- en PDF p.82; unit 412 -->

特定のUSBカメラ(UVC&UAC)用の自動サスペンド機能を無効にします。USBカメラのオートサスペンドを有効にするメカニズムは、drivers/media/usb/uvc/uvc_driver.cがusb_enable_autosuspendインターフェイスを呼び出すドライバによって実装されます。 デフォルトでは、ドライバはすべてのUSBカメラのオートサスペンドを有効にします。 特定のUSBカメラ用の自動監視機能を無効にするには、USB_QUIRK_AUTO_SUSPENDを追加する必要があります。 注意: 最新UpstreamメインラインドライバーはUVC_QUIRK_DISABLE_AUTOSUSPENDを使用しています。 事例紹介 USBカメラ(VID = 0x05a3、PID = 0x9230)のオートサスペンド機能を無効にします。

<!-- en PDF p.82; unit 413 -->

```text
diff --git a/drivers/usb/core/quirks.c b/drivers/usb/core/quirks.c
index 76ac5d6555ae..d799e93b9a0d 100644
--- a/drivers/usb/core/quirks.c
+++ b/drivers/usb/core/quirks.c
@@ -322,6 +322,9 @@ static const struct usb_device_id usb_quirk_list[] = {
        /* Alcor Micro Corp. Hub */
        { USB_DEVICE(0x058f, 0x9254), .driver_info = USB_QUIRK_RESET_RESUME },

+       /* HD Camera Manufacturer */
+       { USB_DEVICE(0x05a3, 0x9230), .driver_info = USB_QUIRK_AUTO_SUSPEND },
```

<!-- en PDF p.82; unit 414 -->

#### 7.3.2 無効なDWC3のホスト・モードUSB2 LPMの特徴 {#732-disable-dwc3-host-mode-usb2-lpm-feature}

<!-- en PDF p.82; unit 415 -->

対応するスコープ: DWC3 コントローラーをサポートするチップは、ホストモードで DWC3 が動作しているときのみ有効です。 方法:dtsi usb dwc3 コントローラーノードにプロパティ snps,usb2-lpm-disable を追加します。 たとえば、RK3568 Linux-5.10 を 取ります。

<!-- en PDF p.82; unit 416 -->

```text
&usbdrd_dwc3 {
        snps,usb2-lpm-disable;
};

&usbhost_dwc3 {
        snps,usb2-lpm-disable;
};
```

<!-- en PDF p.83; unit 417 -->

#### 7.3.3 無効な DWC3 装置モード USB2 LPM 特徴 {#733-disable-dwc3-device-mode-usb2-lpm-feature}

<!-- en PDF p.83; unit 418 -->

対応するスコープ:DWC3コントローラーをサポートするチップは、デバイスモードで動作するDWC3が動作する場合にのみ有効です。 方法:dtsi usb dwc3 コントローラーノードにプロパティ snps,usb2-gadget-lpm-disable を追加します。 たとえば、RK3568 Linux-5.10 を 取ります。

<!-- en PDF p.83; unit 419 -->

```text
&usbdrd_dwc3 {
        snps,usb2-gadget-lpm-disable;
};
```

<!-- en PDF p.83; unit 420 -->

#### 7.3.4 消不能 DWC3 の中断 USB2/USB3 の PHY 特徴 {#734-disable-dwc3-suspend-usb2usb3-phy-feature}

<!-- en PDF p.83; unit 421 -->

対応するスコープ: DWC3 コントローラーをサポートするすべてのチップ、ホストモードとデバイスモードの両方で有効。 方法:dtsi usb dwc3 コントローラー ノードに、プロパティ snps、dis_u2_susphy_quirk および snps、dis_u3_susphy_quirk を追加します。 たとえば、RK3568 Linux-5.10 を 取ります。

<!-- en PDF p.83; unit 422 -->

```text
&usbdrd_dwc3 {
        snps,dis_u2_susphy_quirk;
        snps,dis_u3_susphy_quirk;
};

&usbhost_dwc3 {
        snps,dis_u2_susphy_quirk;
        snps,dis_u3_susphy_quirk;
};
```

<!-- en PDF p.83; unit 423 -->

#### 7.3.5 無効な USB 2.0 PHY 充満検出および動的中断の特徴 {#735-disable-usb-20-phy-charging-detection-and-dynamic-suspend-feature}

<!-- en PDF p.83; unit 424 -->

対象範囲:ドライバーdrivers/phy/rockchip/phy-rockchip-inno-usb2.c例1を使用してすべてのチップ。 rk3568 usb2 phy0 otgポートの充電検出機能を無効にします(また、動的エントリを中断機能に無効化します)

<!-- en PDF p.83; unit 425 -->

```text
&u2phy0_otg {
        rockchip,vbus-always-on;
};
```

<!-- en PDF p.83; unit 426 -->

例2. 充電検出機構を維持しながら、rk3568 usb2 phy0 otgポートを一時停止する動的エントリを無効にします。

<!-- en PDF p.84; unit 427 -->

```text
&u2phy0_otg {
        rockchip,dis-u2-susphy;
};
```

<!-- en PDF p.84; unit 428 -->

### 7.4 USB周辺キークの付加方法 {#74-method-for-adding-usb-peripheral-quirks}

<!-- en PDF p.84; unit 429 -->

さまざまな周辺機器でLinux USBドライバの互換性を向上させるため、USBコアとUSBデバイスクラスドライバーは、特定の周辺機器に問題を処理するためのツール情報を追加サポートします。 一般的なUSB周辺機器:USBフラッシュドライブ、USBハブ、USBハイド、USBカメラ、USBオーディオデバイス。

<!-- en PDF p.84; unit 430 -->

#### LinuxカーネルにUSB Quirksを追加する7.4.1 {#741-adding-usb-quirks-in-the-linux-kernel}

<!-- en PDF p.84; unit 431 -->

LinuxカーネルにUSB周辺機器の quirks を追加するには、2つの主な方法があります。

<!-- en PDF p.84; unit 432 -->

1. ドライバーファイルに直接Quirksを変更する: この方法は、直接、quikドライバファイルを編集し、非GKI(一般的なカーネルインターフェイス)プラットフォームに適しています。

<!-- en PDF p.84; unit 433 -->

2. モジュールパラメーターを使用する: このメソッドは、モジュールにパラメータを渡すことを含みます。GKIと非GKIプラットフォームの両方で適用されます。 方法1:Quirksを直接ドライバファイルに変更する

<!-- en PDF p.84; unit 434 -->

1. デバイスを特定: ベンダー ID (VID) と、USB デバイスの製品 ID (PID) を決定します。

<!-- en PDF p.84; unit 435 -->

2. Quirksテーブルを探します:USBドライバソースコードの適切なツールテーブルを見つけます。 こんなファイルで drivers/usb/core/quirks.c 一般デバイスまたは drivers/usb/storage/unusual_devs.h USB のマス ストレージ装置のため。

<!-- en PDF p.84; unit 436 -->

3. 新規エントリーを追加:VID、PID、および必要な特定の quirk フラグで新しいエントリを quirks 表に追加します。 事例紹介

<!-- en PDF p.84; unit 437 -->

1. USBコアの quirks を追加

<!-- en PDF p.84; unit 438 -->

```text
include/linux/usb/quirks.h
drivers/usb/core/quirks.c

/* Lists of quirky USB devices */
static const struct usb_device_id usb_quirk_list[] = {
        { USB_DEVICE(0x0204, 0x6025), .driver_info = USB_QUIRK_RESET_RESUME },
        { USB_DEVICE(0x21c4, 0x0cd1), .driver_info = USB_QUIRK_NO_LPM },
};

static const struct usb_device_id usb_interface_quirk_list[] = {
        { USB_VENDOR_AND_INTERFACE_INFO(0x046d, USB_CLASS_VIDEO, 1, 0),
          .driver_info = USB_QUIRK_RESET_RESUME },
};

static const struct usb_device_id usb_endpoint_ignore[] = {
        { USB_DEVICE_INTERFACE_NUMBER(0x06f8, 0xb000, 5), .driver_info = 0x01 },
};
```

<!-- en PDF p.85; unit 440 -->

2. USBストレージの quirks を追加

<!-- en PDF p.85; unit 441 -->

```text
include/linux/usb_usual.h
drivers/usb/storage/unusual_devs.h   /* Driver for USB Mass Storage compliant devices
*/
drivers/usb/storage/unusual_uas.h    /* Driver for USB Attached SCSI devices - Unusual
Devices File */

/* Example of USB Mass Storage unusual device */
UNUSUAL_DEV(0x0951, 0x1697, 0x0100, 0x0100,
                    "Kingston",
                    "DT Ultimate G3",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_NO_WP_DETECT)

/* Example of USB Attached SCSI unusual device */
UNUSUAL_DEV(0x0b05, 0x1932, 0x0000, 0x9999,
                    "ASUS",
                    "External HDD",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_IGNORE_UAS)
```

<!-- en PDF p.85; unit 442 -->

3. USBハブのquirksを追加

<!-- en PDF p.85; unit 443 -->

```text
drivers/usb/core/hub.c

/* Example of USB HUB unusual device */
static const struct usb_device_id hub_id_table[] = {
        { .match_flags = USB_DEVICE_ID_MATCH_VENDOR
                       | USB_DEVICE_ID_MATCH_PRODUCT
                       | USB_DEVICE_ID_MATCH_INT_CLASS,
          .idVendor = USB_VENDOR_SMSC,
          .idProduct = USB_PRODUCT_USB5534B,
          .bInterfaceClass = USB_CLASS_HUB,
          .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
};
```

<!-- en PDF p.85; unit 444 -->

4. USB HID の quirks を追加

<!-- en PDF p.85; unit 445 -->

```text
include/linux/hid.h
drivers/hid/hid-quirks.c

/* Example of USB HID unusual device */
static const struct hid_device_id hid_quirks[] = {
        { HID_USB_DEVICE(USB_VENDOR_ID_LOGITECH, USB_DEVICE_ID_LOGITECH_C007),
HID_QUIRK_ALWAYS_POLL },
};
```

<!-- en PDF p.85; unit 446 -->

5. USBカメラのquirksを追加

<!-- en PDF p.86; unit 447 -->

```text
drivers/media/usb/uvc/uvcvideo.h
drivers/media/usb/uvc/uvc_driver.c

/* Example of USB Camera unusual device */
static const struct usb_device_id uvc_ids[] = {
        { .match_flags          = USB_DEVICE_ID_MATCH_DEVICE
                                | USB_DEVICE_ID_MATCH_INT_INFO,
          .idVendor             = 0x05c8,
          .idProduct            = 0x0403,
          .bInterfaceClass      = USB_CLASS_VIDEO,
          .bInterfaceSubClass   = 1,
          .bInterfaceProtocol   = 0,
          .driver_info          = (kernel_ulong_t)&uvc_quirk_fix_bandwidth },
};
```

<!-- en PDF p.86; unit 448 -->

6. USBオーディオのツールを追加

<!-- en PDF p.86; unit 449 -->

```text
sound/usb/usbaudio.h
sound/usb/quirks.c

/* Example of USB Audio unusual device */
static const struct usb_audio_quirk_flags_table quirk_flags_table[] = {
        DEVICE_FLG(0x046d, 0x084c, /* Logitech ConferenceCam Connect */
                   QUIRK_FLAG_GET_SAMPLE_RATE | QUIRK_FLAG_CTL_MSG_DELAY_1M),
};
```

<!-- en PDF p.86; unit 450 -->

方法2. モジュールパラメータ参照カーネル文書を介してパラメーターを渡します。: usbcore、usbhid、およびusb-storageに関連する説明のためのDocumentation/admin-guide/kernel-parameters.txt。 働くメカニズム:

<!-- en PDF p.86; unit 451 -->

1. カーネル起動フェーズでは、quirks_param_ops -> quirks_param_set -> quirk_list を呼び出し、cmdline パラメータから usb の quirks をパースし、解析された quirk 情報を quirk_list に追加します。

<!-- en PDF p.86; unit 452 -->

2. マッチ usb の quirks: usb の enumeration 段階の間に、usb 装置を列挙するとき、ドライバー drivers/usb/core/hub.c は hub_port_init を実行します > usb_detect_quirks -> usb_detect_dynamic_quirks、マッチが見つけられたら quirk_list の usb 装置の vid/pid のための調査、 quirk_list の対応するフラグは、USB デバイスクラスドライバーに渡されます。 例1. GKIプラットフォームは、GKIプラットフォーム上のUSB自動サスペンド機能を無効にし、VID:PID(325d:6410)のLPM機能を無効にし、VID:PID(058f:6387)のスリープウェイクリセット機能を無効にし、VID:PID(174c:x55a)のREPORT_OPCODES機能を無効にし、VID:PID(0bc2:2321)のUAS機能を無効にします。 VID:PID(05e3:0749) の MAX_SECTORS_64 と IGNORE_RESIDUE の quirk 属性を設定します。 device/rockchip/common/modules/make_boot.mk に quirks の設定を追加します。

<!-- en PDF p.87; unit 453 -->

```text
ifeq ($(BOARD_BUILD_GKI),true)
# When GKI enable, pass param to usb through cmdline
# ref:Documentation/admin-guide/kernel-parameters.txt
BOARD_KERNEL_CMDLINE += usbcore.autosuspend=-1
BOARD_KERNEL_CMDLINE += usbcore.quirks=325d:6410:k,058f:6387:e
BOARD_KERNEL_CMDLINE += usb-storage.quirks=174c:x55aa:f,0bc2:2321:u,05e3:0749:mr
endif
```

<!-- en PDF p.87; unit 454 -->

例2. 非GKIプラットフォームは、RK3588プラットフォーム上でUSB自動サスペンド機能を無効にします。

<!-- en PDF p.87; unit 455 -->

```text
arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
chosen: chosen {
        bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0
irqchip.gicv3_pseudo_nmi=0 rcu  usbcore.autosuspend=-1";
};
```

<!-- en PDF p.87; unit 456 -->

#### 7.4.2 USB の quirks を見る {#742-view-usb-quirks}

<!-- en PDF p.87; unit 457 -->

システム ブートの後、次のカーネルノードで USB の quirks 情報を確認してください。

<!-- en PDF p.87; unit 458 -->

```text
cat /proc/cmdline
cat /sys/module/usbcore/parameters/quirks
cat /sys/module/usb_storage/parameters/quirks
cat /sys/module/usbhid/parameters/quirks
cat /sys/module/uvcvideo/parameters/quirks
cat /sys/module/snd_usb_audio/parameters/quirk_flags
```

<!-- en PDF p.88; unit 459 -->

## 8. . 一般的なUSBの質問の分析 {#8-analysis-of-common-usb-questions}

<!-- en PDF p.88; unit 460 -->

### 8.1 装置列挙のログ {#81-device-enumeration-log}

<!-- en PDF p.88; unit 461 -->

#### 8.1.1 USB 2.0 OTG ノーマル ブート ログ {#811-usb-20-otg-normal-boot-log}

<!-- en PDF p.88; unit 462 -->

USBケーブルなしで起動するときのデフォルトモードは装置です。

<!-- en PDF p.88; unit 463 -->

```text
[    8.764441]otg id chg last id -1 currentid 67108864
[    8.764925] PortPower off
[    8.866923] Using Buffer DMA mode
[    8.867280] Periodic Transfer Interrupt Enhancement- disabled
[    8.867787] Multiprocessor InterruptEnhancement - disabled
[    8.868294] OTG VER PARAM: 0, OTG VER FLAG: 0
[    8.868700] ^^^^^^^^^^^^^^^^^Device Mode
```

<!-- en PDF p.88; unit 464 -->

#### 8.1.2 USB 2.0 デバイス ノーマル接続ログ {#812-usb-20-device-normal-connection-log}

<!-- en PDF p.88; unit 465 -->

```text
[  133.368479] ***vbusdetect*
[ 133.500590] Using Buffer DMA mode
[  133.500886] Periodic Transfer InterruptEnhancement - disabled
[  133.501391] Multiprocessor InterruptEnhancement - disabled
[  133.501875] OTG VER PARAM: 0, OTG VER FLAG: 0
[  133.502255] ^^^^^^^^^^^^^^^^^Device Mode
[  133.502630] ***************softconnect!!!*******************
[  133.618581] USB RESET
[  133.710877] android_work: sent ueventUSB_STATE=CONNECTED
[  133.714269] USB RESET
[  133.947001] configfs-gadget gadget: high-speed config #1: b
[  133.947649] android_work: sent ueventUSB_STATE=CONFIGURED
[  133.995447] mtp_open
```

<!-- en PDF p.89; unit 466 -->

#### 8.1.3 USB 2.0 デバイス切断ログ {#813-usb-20-device-disconnect-log}

<!-- en PDF p.89; unit 467 -->

```text
[  187.085682] ********session end ,softdisconnect***********
[  187.086486] android_work: sent ueventUSB_STATE=DISCONNECTED
[  187.087217] mtp_release
```

<!-- en PDF p.89; unit 468 -->

#### 8.1.4 USB 2.0 ホスト LS デバイスログを列挙 {#814-usb-20-host-enumerate-ls-device-log}

<!-- en PDF p.89; unit 469 -->

```text
[  325.412454] usb 2-1: new low-speed USB device number 2 using ohci-platform
[  325.619507] usb 2-1: New USB device found,idVendor=046d, idProduct=c077
[  325.620116] usb 2-1: New USB device strings:Mfr=1, Product=2, SerialNumber=0
[  325.620809] usb 2-1: Product: USB OpticalMouse
[  325.621222] usb 2-1: Manufacturer: Logitech
```

<!-- en PDF p.89; unit 470 -->

#### 8.1.5 USB 2.0 ホストは FS 装置ログを列挙します {#815-usb-20-host-enumerate-fs-device-log}

<!-- en PDF p.89; unit 471 -->

```text
[  370.896519] usb 2-1: new full-speed USB device number 3 using ohci-platform
[  371.109574] usb 2-1: New USB device found,idVendor=1915, idProduct=0199
[  371.110183] usb 2-1: New USB device strings:Mfr=1, Product=2, SerialNumber=0
[  371.110832] usb 2-1: Product: Memsartcontroller
[  371.111251] usb 2-1: Manufacturer: Memsart
[  371.123172] input: Memsart Memsart controlleras /
```

<!-- en PDF p.89; unit 472 -->

#### 8.1.6 USB 2.0 ホストは HS 装置ログを列挙します {#816-usb-20-host-enumerate-hs-device-log}

<!-- en PDF p.89; unit 473 -->

```text
[  405.400521] usb 1-1: new high-speed USB device number 5 using ehci-platform
[  405.536569] usb 1-1: New USB device found,idVendor=0951, idProduct=1687
[  405.537178] usb 1-1: New USB device strings:Mfr=1, Product=2, SerialNumber=3
[  405.537815] usb 1-1: Product: DT R400
[  405.538151] usb 1-1: Manufacturer: Kingston
[  405.538533] usb 1-1: SerialNumber:0018F3D97D02BB91517E017D
[  405.541111] usb-storage 1-1:1.0: USB MassStorage device detected
[  405.542472] scsi host1: usb-storage 1-1:1.0
[  406.584573] scsi 1:0:0:0: Direct-AccessKingston DT R400 PMAP PQ: 0 ANSI: 0 CCS
[  406.586425] sd 1:0:0:0: Attached scsi genericsg0 type 0
[  408.171256] sd 1:0:0:0: [sda] 15646720512-byte logical blocks: (8.01 GB/7.46 GiB)
[  408.172788] sd 1:0:0:0: [sda] Write Protectis off
[  408.173970] sd 1:0:0:0: [sda] No Caching modepage found
[  408.174453] sd 1:0:0:0: [sda] Assuming drivecache: write through
[  408.223001] sda: sda1
[  408.229280] sd 1:0:0:0: [sda] Attached SCSIremovable disk
```

<!-- en PDF p.90; unit 475 -->

#### 8.1.7 USB 2.0 ホスト-LS/FS/HS 装置切断ログ {#817-usb-20-host-lsfshs-device-disconnect-log}

<!-- en PDF p.90; unit 476 -->

```text
[  443.151067] usb 1-1: USB disconnect, devicenumber 3
```

<!-- en PDF p.90; unit 477 -->

#### 8.1.8 USB 3.0 装置正常な関係のログ {#818-usb-30-device-normal-connection-log}

<!-- en PDF p.90; unit 478 -->

```text
[   72.310531] android_work: sent ueventUSB_STATE=CONNECTED
[   72.689120] configfs-gadget gadget: super-speed config #1: b
[   72.690110] android_work: sent ueventUSB_STATE=CONFIGURED
[   72.767950] mtp_open
```

<!-- en PDF p.90; unit 479 -->

#### 8.1.9 USB 3.0 ホストは SS 装置ログを列挙します {#819-usb-30-host-enumerate-ss-device-log}

<!-- en PDF p.90; unit 480 -->

```text
[   26.715320] usb 8-1: new SuperSpeed USB device number 2 using xhci-hcd
[   26.732190] usb 8-1: New USB device found,idVendor=0bc2, idProduct=2320
[   26.732812] usb 8-1: New USB device strings:Mfr=2, Product=3, SerialNumber=1
[   26.733515] usb 8-1: Product: Expansion
[   26.733885] usb 8-1: Manufacturer: Seagate
[   26.734263] usb 8-1: SerialNumber: NA45HT1K
[   26.738410] usb-storage 8-1:1.0: USB MassStorage device detected
[   26.740446] scsi host0: usb-storage 8-1:1.0
[   27.745028] scsi 0:0:0:0: Direct-Access     Seagate Expansion        0608 PQ: 0 ANSI:6
[   27.753066] sd 0:0:0:0: [sda] 1953525167512-byte logical blocks: (1.00 TB/932 GiB)
[   27.754245] sd 0:0:0:0: [sda] Write Protectis off
[   27.754982] sd 0:0:0:0: Attached scsi genericsg0 type 0
[   27.755281] sd 0:0:0:0: [sda] Write cache:enabled, read cache: enabled, doesn't support
DPO or FUA
[   27.783395] sda: sda1
[   27.791561] sd 0:0:0:0: [sda] Attached SCSIdisk
```

<!-- en PDF p.91; unit 481 -->

### 8.2 一般的な質問の分析 {#82-analysis-of-common-questions}

<!-- en PDF p.91; unit 482 -->

#### 8.2.1 USBハードウェア回路の問題 {#821-usb-hardware-circuit-problem}

<!-- en PDF p.91; unit 483 -->

1. 多重メートルを使用して、PHY電源、VCC5V0_OTG、USB_DET、USB_IDの電圧を測定します。

<!-- en PDF p.91; unit 484 -->

2. 振動計によるPHY電源の電圧波紋測定

<!-- en PDF p.91; unit 485 -->

3. oscilloscopeとUSBの目図をテストして下さい。

<!-- en PDF p.91; unit 486 -->

#### 8.2.2 USBデバイスの問題 {#822-usb-device-problem}

<!-- en PDF p.91; unit 487 -->

USBデバイスがPCに通常接続されている現象は、主に以下を含みます。

<!-- en PDF p.91; unit 488 -->

1. シリアルポート出力の通常のログ、USB 2.0デバイスノーモール接続ログを参照してください。

<!-- en PDF p.91; unit 489 -->

2. PCにドライブレターが現れますが、デフォルトではアクセスできません。(Windows 7とMAC OSはデバイスマネージャにのみ表示されます)

<!-- en PDF p.91; unit 490 -->

3. デバイスUIのステータスバーに「USB接続」ロゴが表示されます。

<!-- en PDF p.91; unit 491 -->

4. 接続されているUSBのプロンプトウィンドウを開きます。 デフォルトは、充電器のみモードです。 ドライブレターに「MTP」または「PTP」を選択した後、PCはドライブレターにアクセスすることができます。 課題1:USBが差し込まれると、PCは応答せず、USBの列挙ログなし。 まず、デバイス側で「MTP」「PTP」「ADB」を選択されていることを確認してください。 次に、USB コントローラーがカーネルデバッグインターフェイスを介してデバイスモードとして機能しているかを確認します。 3 番目に、USB のハードウェア回路および USB D+/D- 信号を点検して下さい。 課題2:PCはUSBデバイスを認識し、デバイス側の次のログをダンプすることができません。

<!-- en PDF p.91; unit 492 -->

```text
[36.682587] DWC_OTG: ********softconnect!!!*****************************************
[36.688603] DWC_OTG: USB SUSPEND
[36.807373] DWC_OTG: USB RESET
```

<!-- en PDF p.91; unit 493 -->

USB信号の品質の問題です。 USB の目図をテストし、USB のハードウェア回路を点検して下さい。 問題3:PCに接続すると、カーネルのUSBの列挙ログは正常ですが、PCはデバイスUSBドライバにアクセスできませんが、Andorid USBサーバーの問題です。 アンドロイドログをダンプして、この問題の分析が必要です。 課題4:USBケーブルが不備の場合、UIステータスバーは「USB接続」を表示し、次のログをダンプします。

<!-- en PDF p.91; unit 494 -->

```text
[25.330017] DWC_OTG: USB SUSPEND
```

<!-- en PDF p.91; unit 495 -->

以下のログがなければ:

<!-- en PDF p.91; unit 496 -->

```text
[25.514407] DWC_OTG: session end intr, softdisconnect
```

<!-- en PDF p.92; unit 497 -->

常にUSB_DETの電圧異常によって引き起こされます。 USB_DETの電圧を測定するためにmultimeterを使用して下さい。 通常、USBケーブルがプラグを抜くと電圧が低い(0V)です。 USBケーブルがプラグを抜いた後、電圧が高(~3V)で高くなりますと、接続解除の問題を引き起こします。

<!-- en PDF p.92; unit 498 -->

#### 8.2.3 USBホストの問題 {#823-usb-host-problem}

<!-- en PDF p.92; unit 499 -->

問題1:USBデバイスがUSBホストポートに接続したときにUSBの列挙ログは使用しません。 まず、VBUSの電圧を測定するためにマルチメーターを使用して、通常、VBUSの電圧は5Vでなければなりません。 次に、カーネル USB ドライバーが USB ホスト ドライバーと USB クラス ドライバーをサポートしているかどうかを確認します。 カーネル USB の CONFIG の問題-2 を参照してください。: USB ディスクは最初にマウントできません。カーネルが U ディスクのパーティション情報を特定したかどうかを確認します。 次に、fstabスクリプトのマウントパッチが正しいかを確認します。 問題3: urb transfer_bufferアドレスが整列しない

<!-- en PDF p.92; unit 500 -->

```text
DWC_OTG:dwc_otg_hcd_urb_enqueue urb->transfer_buffer address not align to 4-byte0xd6eab00a
DWC_OTG:dwc_otg_hcd_urb_enqueue urb->transfer_buffer address not align to 4-byte0xccf6140a
```

<!-- en PDF p.92; unit 501 -->

dwc2 otg ドライバーは、urb の転送バッファアドレスが 4 バイト整列される必要があります。 一般的に、urbのバッファアドレスはUSBクラスドライバーに割り当てられているため、対応するUSBクラスドライバーでこの問題を修正しようとします。

<!-- en PDF p.92; unit 502 -->

#### 8.2.4 USBカメラの問題 {#824-usb-camera-problem}

<!-- en PDF p.92; unit 503 -->

1. USBカメラは、まずにオンにすることはできません。 /devディレクトリにあるカメラデバイスノードvideo0 または Video1 があるかどうかを確認してください。 もしそうでなければ、カーネルが正しく設定されているかどうかを確認してください。 ノードがある場合、システムブートの前にUSBカメラがインサートされていることを確認してください。RockchipSDKはデフォルトでUSBカメラのホットプラグをサポートしていないためです。 USBカメラホットプラグインのサポートが必要な場合は、カメラの充電担当のエンジニアにお問い合わせください。 USBドライバは変更する必要はありません。

<!-- en PDF p.92; unit 504 -->

2. 画像ジッタ、画像なし、カメラの異常終了 本体のUSBドライバのフレームロスによる原因となる場合があります。 USBアナライザを使用して、実際のUSB通信データを解析する必要があります。

<!-- en PDF p.92; unit 505 -->

#### 8.2.5 USB充満検出 {#825-usb-charge-detection}

<!-- en PDF p.92; unit 506 -->

USB 2.0 PHYはBC1.2標準の充満検出を支えます。 充電タイプはSDP/CDP/標準DCP(D+/D-short接続)と非標準DCP(D+/D-not接続)の4種類を検知できます。 drivers/phy/rockchip/phy-rockchip-inno-usb2.c SDP を参照して下さい: 標準的な下流港

<!-- en PDF p.93; unit 507 -->

USB 2.0 仕様によると、USB 周辺機器が接続されていない状態であるか、または停止状態にあると、標準のダウンストリームポートは、2.5mA を超える周辺機器の平均電流を提供することができます。周辺機器が接続され、眠らないと、現在の状態は最大 100mA (USB 3.0 150mA) に達します。そして、周辺機器が構成され、眠りにならない場合、最大電流は 500 mA (USB 3.0 900 mA) です。 CDP: 充満下流港 それはUSB 2.0の指定とUSB充満のための最大限に活用された下り回線USBインターフェイスと互換性があります。 それは高い現在の速い充満の必要性を満たすために最高の1.5A電源の流れを提供します。 DCP: 専用充電ポート(USB充電器)BC1.2仕様は、USB周辺機器の認識アクションに合わせて接続が短くなるようUSB充電器でD +とDが必要ですが、USBデバイスと通信する機能はありません。 USB充電タイプの検出プロセスは、次の図に示されます。

<!-- en PDF p.93; unit 508 -->

![英語版のテクニカルフィギュア、PDF p.93](/assets/localized/figures/en/83a8b999338ef973b019.webp)

<!-- en PDF p.93; unit 509 -->

図8-1 USB 充電検出プロセス 典型的な SDP 検出プロセスでは、D+/D- シグナルが以下のように表示されます。

<!-- en PDF p.94; unit 510 -->

![英文技術図 PDF p.94](/assets/localized/figures/en/5e0941a3fb8008191597.webp)

<!-- en PDF p.94; unit 511 -->

図8-2 SDP検出信号 典型的なDCP検出プロセスでは、D+/D-信号が以下のように表示されます。

<!-- en PDF p.95; unit 512 -->

![英文技術図 PDF p.95](/assets/localized/figures/en/60deeb567af56d83f79d.webp)

<!-- en PDF p.95; unit 513 -->

図8-3 DCP検出信号 USB充電器に接続されている場合、充電が遅いことが判明しますが、DCPはSDPとして誤検出され、500 mAに電流セットを充電する。 USBケーブル接続が不安定な場合や充電検知ドライバーが誤った場合にこの問題が発生することがあります。 ステップでステップを固定してみてください。

<!-- en PDF p.95; unit 514 -->

1. USB 充電器に接続してログのプロンプトで充電タイプを判断すると、uart ログをキャプチャします。 通常の充電タイプログはDCPであるべきです。

<!-- en PDF p.95; unit 515 -->

2. ログが充電タイプがSDPである場合、エラー検出が発生しました。 まず、USBケーブルを変更し、再度テストしてみてください。この問題がまだ終了したら、OScilloscope を使って USB ケーブルプラグイン時に D+/D- 信号をキャプチャし、エラーカーネルログと D+/D- シグナルの両方を私たちに送ってください。

<!-- en PDF p.95; unit 516 -->

3. 接続がUSB充電器であり、ログがDCPであることを示すと、ソフトウェアは正常に検出されますが、充電が遅い場合は、ICまたはバッテリーの充電の問題かもしれません。

<!-- en PDF p.95; unit 517 -->

#### 8.2.6 USB転送速度の問題 {#826-usb-transfer-rate-problem}

<!-- en PDF p.95; unit 518 -->

伝送速度に影響を与える主要な要因: USB 信号品質 USB のコントローラー バス頻度

<!-- en PDF p.96; unit 519 -->

CPU/DDR 動作周波数 ストレージ メディアのパフォーマンスを読み、書き込み ストレージ デバイス USB デバイスのクラス ドライバーのフォーマット リファレンス: "Rockchip_Developer_Guide_Linux_USB_Performance_Analysis_CN"

<!-- en PDF p.96; unit 520 -->

#### 8.2.7 USBの通気率 {#827-usb-enumeration-rate}

<!-- en PDF p.96; unit 521 -->

USB列挙のプリントログに注意を払います。USB 2.0と「超高速」はUSB 3.0として認識されます。

<!-- en PDF p.96; unit 522 -->

#### 8.2.8 USB3.0 認識問題 {#828-usb30-recognized-problem}

<!-- en PDF p.96; unit 523 -->

USB3.0 デバイスが差し込まれた後、何も起こりません。トラブルシューティング方法は? USB3.0の列挙プロセスの定義に従って、それはUSB 3.0 PHYのリンク訓練プロセスで一般に立ち往生します、すなわち、USB PHY信号の問題です。 USB3.0アナライザを使用して、リンクトレーニングプロセスをキャプチャし、分析のためにUSB 3.0 Specで説明したLTSSMのステートマシンと組み合わせることができます。

<!-- en PDF p.96; unit 524 -->

#### 8.2.9 USB 3.0ディスクコピーの問題 {#829-usb-30-disk-copy-problem}

<!-- en PDF p.96; unit 525 -->

VBUS の供給電流が PC 側で要件を満たしているかどうかを確認し、比較のための同じ操作を実行します USB 3.0 アナライザを使用して通信プロトコルをキャプチャします。一度送信されたデータブロックのサイズを減らし、 xHCI ドライバを更新し、xHCI デバッグログを開きます

<!-- en PDF p.96; unit 526 -->

#### 8.2.10 USB3.0 カメラの伝送問題 {#8210-usb30-camera-transmission-problem}

<!-- en PDF p.96; unit 527 -->

一般的にはDDRバスへのUSBアクセスの効率に関連しています。 最適化手段: ddr 固定周波数 800MHz; USB QOS を改善します。UVc ドライバーの中断処理効率を最適化し、下部に memcpy 操作を入れます。urb バッファは、デフォルトの dma_alloc_coherent メソッドの代わりに kmalloc 割り当てを使用します。 RK プラットフォームが UVC Gadget の場合、TxFIFO を動的に割り当てて TxFIFO のサイズを上げることができます。

<!-- en PDF p.97; unit 528 -->

### 8.3 PC USBドライバについて {#83-about-pc-usb-driver}

<!-- en PDF p.97; unit 529 -->

開発者は、開発段階のRockchipプラットフォームでUSBダウンロードモード(rockusb)とUSBデバッグモード(ADB)をよく使用しています。

<!-- en PDF p.97; unit 530 -->

1. PC Windows USB のドライバーは Windows の Rockchip のベンダー特別な USB のドライバーを取付ける必要があります。 Rockchipは、Rockchipベンダー専用のUSBドライバをインストールするためのツール「DriverAssitant」を提供します。

<!-- en PDF p.97; unit 531 -->

2. PC Ubuntu USB ドライバー ベンダー専用の USB ドライバーをインストールする必要はありません。

<!-- en PDF p.98; unit 532 -->

## 9. . USB信号の品質テスト {#9-usb-signal-quality-test}

<!-- en PDF p.98; unit 533 -->

ドキュメント「Rockchip_Developer_Guide_USB_SQ_Test_CN」と「Rockchip_Introduction_USB_SQ_Tool_CN」を参照してください。 RockchipUSB SQツール:https://redmine.rockchip.com.cn/documents/113

## 中国のV2.4.0技術追加とソースの違い {#chinese-v240-technical-additions-and-source-differences}

コントローラテーブルは異なります。RK3288 EHCI/OHCIは中国語と英語の0で1です。 中国のxHCIの総計の帯域幅は8Gbpsと英語の8.48Gbpsです。中国デバイスエンドポイントステートメントは、英語リスト7 IN / 6 OUT / 13リソースを必要とします。 これらは、未解決のソースの違いであり、検証済みのハードウェアの制限はありません。 中国語§1.6は、記載されたタイプC PHYをRK3399/RK3399Proに制限します。 英語 §1.3 は、パケットベースの動的 FIFO 割り当てを記述しています。 すべてのArmSoMボードに任意の例を余儀なくしないでください。

### VID/PID とプログラミングツール {#vidpid-and-programming-tools}

中国語§6.3 明示的にRockchipVID 0x2207の使用を制限して、製品開発/デバッグに制限します。 USB-IF認証を求める製品は、USB-IF会員を通じて独自の認定業者IDを取得する必要があります。 マスロム/ローダー Rockusb PID と Google アクセサリ VID/PID は変更されてはならない。 カスタムPIDの場合、ソースはゼロの上位8ビットをお勧めし、Rockchipプログラミングツールがデバイスを誤認しないため、通常のPIDを避けます。 これは通常、PCドライバの読み込みやUSBアプリケーション機能に影響を与えません。 英語の古いテーブルは、ACCESSORY PID 0x18d1 を与えます。一方、中国のテーブルは 0x2d00 を与えます。 両方のソース値が表示されません。 中国語の表とプログラミングツール表は、次の通りです。

Rockchipプログラミングツールは、VID/PID でデバイス機能を識別し、モード切り替えなどの動作を実行できます。 Windows では、config.ini はカスタム VID/PID を追加できます。設定指示に従ってください。

### 中国語の§7.1からの付加的なダバッギング インターフェイス {#additional-debugging-interfaces-from-chinese-71}

実際のチップデバイスコントローラ名で[usbコントローラ名]を置き換えます。 ガジェットをsoft_connectと接続解除し、再接続します。 current_speedは交渉速度を示し、状態は添付されていない/構成されていないような状態を示しています。

```sh
echo disconnect > /sys/class/udc/[usb controller name]/soft_connect
echo connect > /sys/class/udc/[usb controller name]/soft_connect
cat /sys/class/udc/[usb controller name]/current_speed
cat /sys/class/udc/[usb controller name]/state
```

/sys/bus/usb/drivers/usb の下の各 usb* ノードは 1 つのホスト・コントローラーを表します。 結合/結合インターフェイスはそれを再初期化し、付随する周辺機器を再列化します。 Gadget コントローラーは、 /sys/bus/platform/drivers/[usb コントローラ名]/bind と unbind を同様に明示します。中国 RV1126 UVC 回復シーケンスは、ソースコードの補足に保存されます。 チャプターは、USB SQ Toolをhttps://redmine.rockchip.com.cn/documents/109;でリンクします。英語の最終章は/documents/113をリンクします。 これらの異なるソースリンクは保持されます。

### 中国§8.2からの追加の欠陥分析 {#additional-fault-analysis-from-chinese-82}

複数のコントローラーが物理的な港を共有するか、または1つのコントローラーが複数の港を役立つとき、電子スイッチは信号および力に通すかもしれません。 コントローラーの電源制御は独立し、切られた関係が有効である必要がありなければなりません。 シナリオ1: 1つの物理的な港は装置のためのホストおよびUSB 2.0 OTGのためのUSB 2.0のホストを使用します。 ホストでは、ホストコントローラに信号をルートし、デバイスVBUS検出を妨げずにVBUS供給を使用する。デバイスでは、OTGへの経路をONGにし、PCからVBUSを取り込む。 シナリオ2: 1つのOTGコントローラーは別のホストおよび装置港をサーブします。 ホスト・ルートでは、デバイス・ルートDP/DMで5V/500mAとホスト・ポートに、デバイス・ポートにDX/DMを経由して、PCが開発した5Vだけを検出します。

デバイスログなし: デバイスモード、回路、信号を確認し、USB_DET がインサートの低高上昇を検証します。 通常のカーネルの列挙が、アプリケーションアクセスなし: MTP/PTP を選択し、ログカットをキャプチャし、Android の vold/mtpserver メンテナにデバッグを依頼します。 成功する接続後のエラーをコピー: 目図をテストし、USBトラフィックをキャプチャします。 Flash/SDタイムアウトを確認します(ソースはWindows XPで10秒ごとに再接続ログを記述します)。 障害が同じコピーポジションで常に発生している場合は、パーティションのエラーを確認してください。 ソースは、E: としてマウントされたパーティションに `chkdsk E: /f` を提案します。 これにより、ファイルシステムが変更され、ソース素材として保存され、実行されていない。 侵入後、持続的に高いVBUSは、サスペンション/ウェイクアップに影響し、ハードウェア調査を必要とします。

機能するホストは、5V および少なくとも 500mA を提供し、標準的な enumeration をログに記録します。 ログなし:スイッチ配線、ホストモード、供給の確認 クラスのドライバーログなしでエンタレーション: 必要なカーネルクラスドライバーを有効にします。 カーネルログとデバイスノードが完全に完了しますが、Androidアクセスなし: Androidの統合は不完全です。 ストレージでは、メディアライブラリ/ファイルマネージャの /udisk で /dev/block/sda をマウントする必要があります。 HID は Android サポートも必要です。 /system/etc/vold.fstab のインスペクト ソース例マウントパスは、usb20_OTGコントローラーやusb1サフィックスを実際に必要とすることができます。元のdev_mountコマンドは以下に保存されます。 Android のメンテナを相談してください。 transfer_bufferは4バイトの整列が必要です。これはusb_control_msgのデータ引数にも適用されます。 OTG-as-Host が検出失敗:カーネル OTG の設定、低 ID レベル、5V VBUS をチェックし、故障ログを収集します。

設定や起動時のインサートチェックをしてもカメラが故障してしまうため、USB/Cameraメンテナにログを供給します。 カメラホットプラグは、USBドライバの変更ではなく、Androidのカメラの変更が必要です。 充電器の誤植については、中国は、ケーブルを変更した後、マルチメーターでD + / D -ショートニングをチェックする指示を付加的にします。 PCロックスブドライバの場合、中国語は明示的にRK3399のDriverAssitant v4.4が必要です。 プログラミングされていないかアップグレードモードチップはロックスブを使用し、USBデバッグ機能付き実行デバイスはADBを使用します。

## 日 時 USB開発リソース {#10-usb-development-resources}

中国語§10はRedmine → FAEプロジェクト → ドキュメント: https://redmine.rockchip.com.cn/documents/113. Access では、USB 文書、参照デザイン、共通問題解決方法を見つけます。 このページは英語の文章を読んでいます。


## Type-C ピンアウトの編集可能トランスクリプション {#editable-transcription-of-type-c-pinout}

| ピン | 信号 | ピン | 信号 |
| --- | --- | --- | --- |
| A1 | GND | B1 | GND |
| A2 | TX1+ | B2 | TX2+ |
| A3 | TX1− | B3 | TX2− |
| A4 | VBUS | B4 | VBUS |
| A5 | CC1 | B5 | CC2 |
| A6 | D+ | B6 | D+ |
| A7 | D− | B7 | D− |
| A8 | SBU1 | B8 | SBU2 |
| A9 | VBUS | B9 | VBUS |
| A10 | RX2− | B10 | RX1− |
| A11 | RX2+ | B11 | RX1+ |
| A12 | GND | B12 | GND |

## 代替ソースコードの違い {#alternate-source-code-differences}

中国語のリソースブロックは、ページ分割やコメントの違いなど、英語ブロックとは異なる。 オリジナルの例ではなく、実行するスクリプトはひとつではありません。 比較のためにパラメーターを保持します。

<!-- cn PDF p.25; unit 149 -->

CN・PDF p.25・#149**

```text
Device Drivers  --->
    -*- Support for Host-side USB
```

<!-- cn PDF p.26; unit 150 -->

CN・PDF p.26・#150**

```text
[*] USB support  --->
    ...
    <*> xHCI HCD (USB 3.0) support
    -*- Generic xHCI driver for a platform device
    ...
    <*> EHCI HCD (USB 2.0) support
    [ ]     Root Hub Transaction Translators
    [*]     Improved Transaction Translator scheduling
    <*> Generic EHCI driver for a platform device
    ...
    <*> OHCI HCD (USB 1.1) support
    < >     OHCI support for PCI-bus USB controllers
    <*>     Generic OHCI driver for a platform device
```

<!-- cn PDF p.26; unit 156 -->

CN・PDF p.26・#156**

```text
DeviceDrivers  --->
    [*]USB support  --->
        [*] USB Gadget Support  --->
            ...
```

<!-- cn PDF p.27; unit 157 -->

CN・PDF p.27・#157**

```text
USBGadget Drivers (USB functions configurable through configfs)  --->
    [ ]       Generic serial bulk in/out
    [*]       Abstract Control Model (CDC ACM)
    [ ]       Object Exchange Model (CDC OBEX)
    [ ]       Network Control Model (CDC NCM)
    [ ]       Ethernet Control Model (CDC ECM)
    [ ]       Ethernet Control Model (CDC ECM) subset
    [*]       RNDIS
    [ ]       Ethernet Emulation Model (EEM)
    [*]       Mass storage
    [ ]       Loopback and sourcesink function (for testing)
    [*]       Function filesystem (FunctionFS)
    [*]       MTP gadget
    [*]         PTP gadget
    [*]       Accessory gadget
    [*]         Audio Source gadget
    [*]       Uevent notification of Gadget state
    [ ]       Audio Class 1.0
    [ ]       Audio Class 2.0
    [*]       MIDI function
    [ ]       HID function
    [ ]       USB Webcam function
    [ ]       Printer function
```

<!-- cn PDF p.27; unit 162 -->

CN・PDF p.27・#162**

```text
Device Drivers --->
    SCSI device support --->
        <*> SCSI device support
        [ ] SCSI: use blk-mq I/O path by default
        [*] legacy /proc/scsi/ support
            *** SCSI support type (disk, tape, CD-ROM) ***
        <*> SCSI disk support
        < > SCSI tape support
        < > SCSI OnStream SC-x0 tape support
        < > SCSI CDROM support
        <*> SCSI generic support
        <*> SCSI media changer support
        [*] Verbose SCSI error reporting (kernel size +=75K)
        [*] SCSI logging facility
```

<!-- cn PDF p.28; unit 163 -->

CN・PDF p.28・#163**

```text
[*] Asynchronous SCSI scanning
    SCSI Transports  --->
[*] SCSI low-level drivers  --->
[ ] PCMCIA SCSI adapter support  ----
[ ] SCSI Device Handlers  ----
```

<!-- cn PDF p.28; unit 170 -->

CN・PDF p.28・#170**

```text
Device Driver --->
    [*] Network device support  --->
        <*>   PPP (point-to-point protocol) support
            <*>     PPP BSD-Compress compression
            <*>     PPP Deflate compression
            [*]     PPP filtering
            <*>     PPP MPPE compression (encryption)
            [*]     PPP multilink support
            <*>     PPP over Ethernet
            <*>     PPP over L2TP
            <*>     PPP on L2TP Access Concentrator
            <*>     PPP on PPTP Network Server
            <*>     PPP support for async serial ports
            <*>     PPP support for sync tty ports
```

<!-- cn PDF p.30; unit 183 -->

CN・PDF p.30・#183**

```text
Device Driver --->
    [*] Network device support  --->
        <*> USB Network Adapters  --->
            <*> USB CATC NetMate-based Ethernet device support
            <*> USB KLSI KL5USB101-based ethernet device support
            <*> USB Pegasus/Pegasus-II based ethernet device support
            <*> USB RTL8150 based ethernet device support
            <*> Realtek RTL8152/RTL8153 Based USB Ethernet Adapters
            < > Microchip LAN78XX Based USB Ethernet Adapters
            <*> Multi-purpose USB Networking Framework
            <*>     ASIX AX88xxx Based USB 2.0 Ethernet Adapters
            <*>     ASIX AX88179/178A USB 3.0/2.0 to Gigabit Ethernet
            -*- CDC Ethernet support (smart devices such as cable modems)
            <*> CDC EEM support
            -*- CDC NCM support
            < > Huawei NCM embedded AT channel support
            <*> CDC MBIM support
            <*> Davicom DM96xx based USB 10/100 ethernet devices
            < > CoreChip-sz SR9700 based USB 1.1 10/100 ethernet devices
            < > CoreChip-sz SR9800 based USB 2.0 10/100 ethernet devices
            <*> SMSC LAN75XX based USB 2.0 gigabit ethernet devices
            <*> SMSC LAN95XX based USB 2.0 10/100 ethernet devices
            <*> GeneSys GL620USB-A based cables
            <*> NetChip 1080 based cables (Laplink, ...)
            <*> Prolific PL-2301/2302/25A1/27A1 based cables
            <*> MosChip MCS7830 based Ethernet adapters
            <*> Host for RNDIS and ActiveSync devices
            <*> Simple USB Network Links (CDC Ethernet subset)
            [*]     ALi M5632 based 'USB 2.0 Data Link' cables
            [*]     AnchorChips 2720 based cables (Xircom PGUNET, ...)
            [*]     eTEK based host-to-host cables (Advance, Belkin, ...)
            [*]     Embedded ARM Linux links (iPaq, ...)
            [*]     Epson 2888 based firmware (DEVELOPMENT)
            [*]     KT Technology KC2190 based cables (InstaNet)
            <*> Sharp Zaurus (stock ROMs) and compatible
            <*> Conexant CX82310 USB ethernet port
            <*> Samsung Kalmia based LTE USB modem
            <*> QMI WWAN driver for Qualcomm MSM based 3G and LTE modems
            <*> Option USB High Speed Mobile Devices
            <*> Intellon PLC based usb adapter
            <*> Apple iPhone USB Ethernet driver
            <*> USB-to-WWAN Driver for Sierra Wireless modems
            < > LG VL600 modem dongle
            < > QingHeng CH9200 USB ethernet support
```

<!-- cn PDF p.31; unit 190 -->

CN・PDF p.31・#190**

```text
Device Drivers --->
    [*] USB support --->
        -*- Support for Host-side USB
        ...
        [*]     Disable external hubs
```

<!-- cn PDF p.32; unit 199 -->

CN・PDF p.32・#199**

```text
grf: syscon@ff770000 {
    compatible = "rockchip,rk3399-grf", "syscon", "simple-mfd";
    reg = <0x0 0xff770000 0x0 0x10000>;
    #address-cells = <1>;
    #size-cells = <1>;

    u2phy0: usb2-phy@e450 {
        compatible = "rockchip,rk3399-usb2phy";
```

<!-- cn PDF p.33; unit 200 -->

CN・PDF p.33・#200**

```text
        reg = <0xe450 0x10>;
        clocks = <&cru SCLK_USB2PHY0_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        clock-output-names = "clk_usbphy0_480m";
        status = "disabled";

        u2phy0_host: host-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 27 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "linestate";
            status = "disabled";
        };

        u2phy0_otg: otg-port {
            #phy-cells = <0>;
            interrupts = <GIC_SPI 103 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 104 IRQ_TYPE_LEVEL_HIGH 0>,
                         <GIC_SPI 106 IRQ_TYPE_LEVEL_HIGH 0>;
            interrupt-names = "otg-bvalid", "otg-id",
                              "linestate";
            status = "disabled";
        };
    };
};
```

<!-- cn PDF p.33; unit 202 -->

CN・PDF p.33・#202**

```text
vcc5v0_host: vcc5v0-host-regulator {
    compatible = "regulator-fixed";
    enable-active-high;
    gpio = <&gpio4 25 GPIO_ACTIVE_HIGH>;
    pinctrl-names = "default";
    pinctrl-0 = <&host_vbus_drv>;
    regulator-name = "vcc5v0_host";
    regulator-always-on;
};

usb2 {
    host_vbus_drv: host-vbus-drv {
        rockchip,pins =
                <4 25 RK_FUNC_GPIO &pcfg_pull_none>;
    };
};
```

<!-- cn PDF p.34; unit 209 -->

CN・PDF p.34・#209**

```text
tcphy0: phy@ff7c0000 {
    compatible = "rockchip,rk3399-typec-phy";
    reg = <0x0 0xff7c0000 0x0 0x40000>;
    rockchip,grf = <&grf>;
    #phy-cells = <1>;
```

<!-- cn PDF p.35; unit 210 -->

CN・PDF p.35・#210**

```text
    clocks = <&cru SCLK_UPHY0_TCPDCORE>,
             <&cru SCLK_UPHY0_TCPDPHY_REF>;
    clock-names = "tcpdcore", "tcpdphy-ref";
    assigned-clocks = <&cru SCLK_UPHY0_TCPDCORE>;
    assigned-clock-rates = <50000000>;
    power-domains = <&power RK3399_PD_TCPD0>;
    resets = <&cru SRST_UPHY0>,
             <&cru SRST_UPHY0_PIPE_L00>,
             <&cru SRST_P_UPHY0_TCPHY>;
    reset-names = "uphy", "uphy-pipe", "uphy-tcphy";
    rockchip,typec-conn-dir = <0xe580 0 16>;
    rockchip,usb3tousb2-en = <0xe580 3 19>;
    rockchip,usb3-host-disable = <0x2434 0 16>;
    rockchip,usb3-host-port = <0x2434 12 28>;
    rockchip,external-psm = <0xe588 14 30>;
    rockchip,pipe-status = <0xe5c0 0 0>;
    rockchip,uphy-dp-sel = <0x6268 19 19>;
    status = "disabled";

    tcphy0_dp: dp-port {
        #phy-cells = <0>;
    };

    tcphy0_usb3: usb3-port {
        #phy-cells = <0>;
    };
};
```

<!-- cn PDF p.37; unit 226 -->

CN・PDF p.37・#226**

```text
usb20_otg: usb@ff580000 {
    compatible = "rockchip,rk3328-usb", "rockchip,rk3066-usb",
                 "snps,dwc2";
    reg = <0x0 0xff580000 0x0 0x40000>;
    interrupts = <GIC_SPI 23 IRQ_TYPE_LEVEL_HIGH>;
    clocks = <&cru HCLK_OTG>, <&cru HCLK_OTG_PMU>;
    clock-names = "otg", "otg_pmu";
    dr_mode = "otg";
    g-np-tx-fifo-size = <16>;
    g-rx-fifo-size = <275>;
    g-tx-fifo-size = <256 128 128 64 64 32>;
    g-use-dma;
    phys = <&u2phy_otg>;
    phy-names = "usb2-phy";
    status = "disabled";
};
```

<!-- cn PDF p.38; unit 233 -->

CN・PDF p.38・#233**

```text
usbdrd3_0: usb0 {
        compatible = "rockchip,rk3399-dwc3";
        clocks = <&cru SCLK_USB3OTG0_REF>, <&cru SCLK_USB3OTG0_SUSPEND>,
```

<!-- cn PDF p.39; unit 234 -->

CN・PDF p.39・#234**

```text
         <&cru ACLK_USB3OTG0>, <&cru ACLK_USB3_GRF>;
    clock-names = "ref_clk", "suspend_clk",
              "bus_clk", "grf_clk";
    power-domains = <&power RK3399_PD_USB3>;
    resets = <&cru SRST_A_USB3_OTG0>;
    reset-names = "usb3-otg";
    #address-cells = <2>;
    #size-cells = <2>;
    ranges;
    status = "disabled";

    usbdrd_dwc3_0: dwc3@fe800000 {
        compatible = "snps,dwc3";
        reg = <0x0 0xfe800000 0x0 0x100000>;
        interrupts = <GIC_SPI 105 IRQ_TYPE_LEVEL_HIGH 0>;
        dr_mode = "otg";
        phys = <&u2phy0_otg>, <&tcphy0_usb3>;
        phy-names = "usb2-phy", "usb3-phy";
        phy_type = "utmi_wide";
        snps,dis_enblslpm_quirk;
        snps,dis-u2-freeclk-exists-quirk;
        snps,dis_u2_susphy_quirk;
        snps,dis-del-phy-power-chg-quirk;
        snps,tx-ipgap-linecheck-dis-quirk;
        snps,xhci-slow-suspend-quirk;
        snps,xhci-trb-ent-quirk;
        snps,usb3-warm-reset-on-resume-quirk;
        status = "disabled";
    };
};
```

<!-- cn PDF p.39; unit 239 -->

CN・PDF p.39・#239**

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        /* 硬件设计对电平做了反向处理，这⾥必须配置为 GPIO_ACTIVE_LOW */
        vbus-gpio = <&gpio1 RK_PC5 GPIO_ACTIVE_LOW>;
        pinctrl-names = "default";
```

<!-- cn PDF p.40; unit 240 -->

CN・PDF p.40・#240**

```text
        pinctrl-0 = <&usb_extcon_vbus>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_vbus: usb-extcon-vbus {
                rockchip,pins = <1 RK_PC5 RK_FUNC_GPIO &pcfg_pull_none>;
            };
        };
};

&u2phy_otg0 {
        /* 添加属性 rockchip,gpio-vbus-det，表⽰ phy 驱动⽀持 VBUS GPIO 检测⽅式 */
        rockchip,gpio-vbus-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- cn PDF p.40; unit 245 -->

CN・PDF p.40・#245**

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* 注意 pinctrl-names 要设置为 default, 否则 pinctrl 节点的 pcfg_pull_up 配置会不⽣效 */
        pinctrl-names = "default";
        pinctrl-0 = <&usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
```

<!-- cn PDF p.41; unit 246 -->

CN・PDF p.41・#246**

```text
                        /* ID 默认要内部拉⾼，配置为 pcfg_pull_up */
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};

&u2phy_otg0 {
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- cn PDF p.41; unit 249 -->

CN・PDF p.41・#249**

```text
extcon_usb: extcon-usb {
        compatible = "linux,extcon-usb-gpio";
        vbus-gpio = <&gpio3 RK_PB2 GPIO_ACTIVE_LOW>;
        id-gpio = <&gpio3 RK_PB4 GPIO_ACTIVE_HIGH>;
        /* 注意 pinctrl-names 要设置为 default, 否则 pinctrl 节点的 pcfg_pull_up 配置会不⽣效 */
        pinctrl-names = "default";
        /* 注意 pinctrl-0 同时引⽤ usb_extcon_vbus 和 usb_extcon_id */
        pinctrl-0 = <&usb_extcon_vbus &usb_extcon_id>;
        status = "okay";
};

&pinctrl {
        usb {
                usb_extcon_id: usb-extcon-id {
                        rockchip,pins = <3 RK_PB4 RK_FUNC_GPIO &pcfg_pull_up>;
                };

                usb_extcon_vbus: usb-extcon-vbus {
                        rockchip,pins = <3 RK_PB2 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

&u2phy_otg0 {
        rockchip,gpio-vbus-det;
        rockchip,gpio-id-det;
        status = "okay";
};

&usb2phy {
```

<!-- cn PDF p.42; unit 250 -->

CN・PDF p.42・#250**

```text
        extcon = <&extcon_usb>;
        status = "okay";
};
```

<!-- cn PDF p.45; unit 268 -->

CN・PDF p.45・#268**

```text
static const struct rockchip_usb2phy_cfg rk3399_phy_cfgs[] = {
        {
                .reg            = 0xe450,
                .num_ports      = 2,
                .phy_tuning     = rk3399_usb2phy_tuning,
                .clkout_ctl     = { 0xe450, 4, 4, 1, 0 },
                .port_cfgs      = {
                        [USB2PHY_PORT_OTG] = {
                                .phy_sus = { 0xe454, 8, 0, 0x052, 0x1d1 },
                                .bvalid_det_en  = { 0xe3c0, 3, 3, 0, 1 },
                                .bvalid_det_st  = { 0xe3e0, 3, 3, 0, 1 },
                                .bvalid_det_clr = { 0xe3d0, 3, 3, 0, 1 },
                                .bypass_dm_en   = { 0xe450, 2, 2, 0, 1 },
                                .bypass_sel     = { 0xe450, 3, 3, 0, 1 },
                                .idfall_det_en  = { 0xe3c0, 5, 5, 0, 1 },
                                .idfall_det_st  = { 0xe3e0, 5, 5, 0, 1 },
                                .idfall_det_clr = { 0xe3d0, 5, 5, 0, 1 },
                                .idrise_det_en  = { 0xe3c0, 4, 4, 0, 1 },
                                .idrise_det_st  = { 0xe3e0, 4, 4, 0, 1 },
                                .idrise_det_clr = { 0xe3d0, 4, 4, 0, 1 },
                                .ls_det_en      = { 0xe3c0, 2, 2, 0, 1 },
                                .ls_det_st      = { 0xe3e0, 2, 2, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 2, 2, 0, 1 },
                                .utmi_avalid    = { 0xe2ac, 7, 7, 0, 1 },
                                .utmi_bvalid    = { 0xe2ac, 12, 12, 0, 1 },
                                .utmi_iddig     = { 0xe2ac, 8, 8, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 14, 13, 0, 1 },
                                .vbus_det_en    = { 0x449c, 15, 15, 1, 0 },
                        },
                        [USB2PHY_PORT_HOST] = {
                                .phy_sus        = { 0xe458, 1, 0, 0x2, 0x1 },
                                .ls_det_en      = { 0xe3c0, 6, 6, 0, 1 },
                                .ls_det_st      = { 0xe3e0, 6, 6, 0, 1 },
                                .ls_det_clr     = { 0xe3d0, 6, 6, 0, 1 },
                                .utmi_ls        = { 0xe2ac, 22, 21, 0, 1 },
                                .utmi_hstdet    = { 0xe2ac, 23, 23, 0, 1 }
                        }
```

<!-- cn PDF p.46; unit 269 -->

CN・PDF p.46・#269**

```text
        },
        .chg_det = {
                .opmode         = { 0xe454, 3, 0, 5, 1 },
                .cp_det         = { 0xe2ac, 2, 2, 0, 1 },
                .dcp_det        = { 0xe2ac, 1, 1, 0, 1 },
                .dp_det         = { 0xe2ac, 0, 0, 0, 1 },
                .idm_sink_en    = { 0xe450, 8, 8, 0, 1 },
                .idp_sink_en    = { 0xe450, 7, 7, 0, 1 },
                .idp_src_en     = { 0xe450, 9, 9, 0, 1 },
                .rdm_pdwn_en    = { 0xe450, 10, 10, 0, 1 },
                .vdm_src_en     = { 0xe450, 12, 12, 0, 1 },
                .vdp_src_en     = { 0xe450, 11, 11, 0, 1 },
        },
},
{
        .reg            = 0xe460,
        .num_ports      = 2,
        .phy_tuning     = rk3399_usb2phy_tuning,
        .clkout_ctl     = { 0xe460, 4, 4, 1, 0 },
        .port_cfgs      = {
                [USB2PHY_PORT_OTG] = {
                        .phy_sus = { 0xe464, 8, 0, 0x052, 0x1d1 },
                        .bvalid_det_en  = { 0xe3c0, 8, 8, 0, 1 },
                        .bvalid_det_st  = { 0xe3e0, 8, 8, 0, 1 },
                        .bvalid_det_clr = { 0xe3d0, 8, 8, 0, 1 },
                        .idfall_det_en  = { 0xe3c0, 10, 10, 0, 1 },
                        .idfall_det_st  = { 0xe3e0, 10, 10, 0, 1 },
                        .idfall_det_clr = { 0xe3d0, 10, 10, 0, 1 },
                        .idrise_det_en  = { 0xe3c0, 9, 9, 0, 1 },
                        .idrise_det_st  = { 0xe3e0, 9, 9, 0, 1 },
                        .idrise_det_clr = { 0xe3d0, 9, 9, 0, 1 },
                        .ls_det_en      = { 0xe3c0, 7, 7, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 7, 7, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 7, 7, 0, 1 },
                        .utmi_avalid    = { 0xe2ac, 10, 10, 0, 1 },
                        .utmi_bvalid    = { 0xe2ac, 16, 16, 0, 1 },
                        .utmi_iddig     = { 0xe2ac, 11, 11, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 18, 17, 0, 1 },
                        .vbus_det_en    = { 0x451c, 15, 15, 1, 0 },
                },
                [USB2PHY_PORT_HOST] = {
                        .phy_sus        = { 0xe468, 1, 0, 0x2, 0x1 },
                        .ls_det_en      = { 0xe3c0, 11, 11, 0, 1 },
                        .ls_det_st      = { 0xe3e0, 11, 11, 0, 1 },
                        .ls_det_clr     = { 0xe3d0, 11, 11, 0, 1 },
                        .utmi_ls        = { 0xe2ac, 26, 25, 0, 1 },
                        .utmi_hstdet    = { 0xe2ac, 27, 27, 0, 1 }
                }
        },
        .chg_det = {
                .opmode         = { 0xe464, 3, 0, 5, 1 },
                .cp_det         = { 0xe2ac, 5, 5, 0, 1 },
                .dcp_det        = { 0xe2ac, 4, 4, 0, 1 },
```

<!-- cn PDF p.47; unit 270 -->

CN・PDF p.47・#270**

```text
                        .dp_det         = { 0xe2ac, 3, 3, 0, 1 },
                        .idm_sink_en    = { 0xe460, 8, 8, 0, 1 },
                        .idp_sink_en    = { 0xe460, 7, 7, 0, 1 },
                        .idp_src_en     = { 0xe460, 9, 9, 0, 1 },
                        .rdm_pdwn_en    = { 0xe460, 10, 10, 0, 1 },
                        .vdm_src_en     = { 0xe460, 12, 12, 0, 1 },
                        .vdp_src_en     = { 0xe460, 11, 11, 0, 1 },
                },
        },
        { /* sentinel */ }
};
```

<!-- cn PDF p.54; unit 301 -->

CN・PDF p.54・#301**

```text
~/src/android_Q/kernel/drivers/usb/dwc2$ tree
.
├── core.c        (dwc2 core reset, 配置 core param等通⽤操作)
├── core.h
├── core_intr.c   (dwc2 通⽤中断事件，包括otg intr，id intr，wakeup intr等)
├── debugfs.c     (dwc2 调试接⼝，⽐如打印寄存器信息)
├── debug.h
├── gadget.c      (dwc2 gadget mode相关的所有任务，如 gadget 初始化，gadget 中断事件)
├── hcd.c         (dwc2 host mode相关任务以及core init，phy init，device/host mode切换)
├── hcd_ddma.c    (dwc2 descriptor DMA相关的任务)
├── hcd.h
├── hcd_intr.c    (dwc2 host mode的所有中断事件处理)
├── hcd_queue.c   (dwc2 host mode的传输队列处理)
├── hw.h
├── Kconfig
├── Makefile
├── pci.c         (pci 总线接⼝的初始化，Rockchip dwc2使⽤ AHB 总线)
└── platform.c    (实现dwc2 probe，根据不同芯⽚的core_params配置，初始化dwc2 lowlevel hw
resources)
```

<!-- cn PDF p.54; unit 306 -->

CN・PDF p.54・#306**

```text
rk3288:/sys/devices/platform/ff580000.usb # ls
busconnected  fr_interval gsnpsid   modalias       regoffset     uevent
buspower      gadget      guid      mode           regvalue      usb5
bussuspend    ggpio       gusbcfg   mode_ch_tim_en remote_wakeup wr_reg_test
```

<!-- cn PDF p.55; unit 307 -->

CN・PDF p.55・#307**

```text
devspeed      gnptxfsiz   hcd_frrem pools          spramdump
disconnect_us gotgctl     hcddump   power          subsystem
driver        gpvndctl    hprt0     rd_reg_test    test_sq
enumspeed     grxfsiz     hptxfsiz  regdump        udc

rk3288:/sys/devices/platform/ff580000.usb/driver # ls
bind       dwc_otg_conn_en force_usb_mode uevent vbus_status
debuglevel ff580000.usb    op_state       unbind versio
```

<!-- cn PDF p.56; unit 317 -->

CN・PDF p.56・#317**

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ehci-dbg.c      (ehci debugfs调试接⼝，如打印 ehci 寄存器信息)
├── ehci.h
├── ehci-hcd.c      (ehci 控制器的初始化，中断事件处理，urb 队列的管理等)
├── ehci-hub.c      (ehci root hub 的控制和状态查询，bus suspend/resume)
├── ehci-mem.c      (ehci mem 的分配和初始化，qtd/qh资源的分配和初始化)
├── ehci-pci.c      (pci 总线接⼝的初始化，Rockchip ehci使⽤ AHB 总线，不使⽤该驱动)
├── ehci-platform.c (ehci 通⽤平台驱动，实现ehci probe，向usb bus注册ehci hcd，使能ehci控制器)
├── ehci-q.c        (ehci qtd/qh传输队列的处理)
├── ehci-sched.c    (ehci interrupt, iso, split iso的周期传输调度处理)
├── ehci-sysfs.c    (ehci sysfs调试接⼝，显⽰ companion 控制器，显⽰ uframe_periodic_max)
├── ehci-timer.c    (ehci timer相关的任务处理)
```

<!-- cn PDF p.56; unit 319 -->

CN・PDF p.56・#319**

```text
static const struct hc_driver ehci_hc_driver = {
    .description =      hcd_name,
    .product_desc =     "EHCI Host Controller",
    .hcd_priv_size =    sizeof(struct ehci_hcd),
    /*
     * generic hardware linkage
     */
    .irq =          ehci_irq,
    .flags =        HCD_MEMORY | HCD_USB2 | HCD_BH,
    /*
     * basic lifecycle operations
     */
    .reset =        ehci_setup,
    .start =        ehci_run,
    .stop =         ehci_stop,
    .shutdown =     ehci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      ehci_urb_enqueue,
```

<!-- cn PDF p.57; unit 320 -->

CN・PDF p.57・#320**

```text
    .urb_dequeue =      ehci_urb_dequeue,
    .endpoint_disable = ehci_endpoint_disable,
    .endpoint_reset =   ehci_endpoint_reset,
    .clear_tt_buffer_complete = ehci_clear_tt_buffer_complete,
    /*
     * scheduling support
     */
    .get_frame_number = ehci_get_frame,
    /*
     * root hub support
     */
    .hub_status_data =  ehci_hub_status_data,
    .hub_control =      ehci_hub_control,
    .bus_suspend =      ehci_bus_suspend,
    .bus_resume =       ehci_bus_resume,
    .relinquish_port =  ehci_relinquish_port,
    .port_handed_over = ehci_port_handed_over,
    /*
     * device support
     */
    .free_dev =     ehci_remove_device,
};
```

<!-- cn PDF p.57; unit 322 -->

CN・PDF p.57・#322**

```text
~/src/android_Q/kernel/drivers/usb/host$ tree
├── ohci-dbg.c     (ohci debugfs调试接⼝，如打印 ohci 寄存器信息)
├── ohci.h
├── ohci-hcd.c     (ohci 控制器的初始化，中断事件处理，urb 队列的管理等)
├── ohci-hub.c     (ohci root hub 的控制和状态查询，bus suspend/resume)
├── ohci-mem.c     (ohci mem 的分配和初始化，td/ed资源的分配和初始化)
├── ohci-pci.c     (pci 总线接⼝的初始化，Rockchip ohci使⽤ AHB 总线，不使⽤该驱动⽂件)
├── ohci-platform.c(ohci 通⽤平台驱动，实现ohci probe，向usb bus注册ohci hcd，使能ohci控制器)
├── ohci-q.c       (ohci td/ed传输队列的处理)
```

<!-- cn PDF p.57; unit 324 -->

CN・PDF p.57・#324**

```text
static const struct hc_driver ohci_hc_driver = {
    .description =          hcd_name,
    .product_desc =         "OHCI Host Controller",
    .hcd_priv_size =        sizeof(struct ohci_hcd),
    /*
     * generic hardware linkage
    */
    .irq =                  ohci_irq,
    .flags =                HCD_MEMORY | HCD_USB11,
```

<!-- cn PDF p.58; unit 325 -->

CN・PDF p.58・#325**

```text
    /*
    * basic lifecycle operations
    */
    .reset =                ohci_setup,
    .start =                ohci_start,
    .stop =                 ohci_stop,
    .shutdown =             ohci_shutdown,
    /*
     * managing i/o requests and associated device resources
    */
    .urb_enqueue =          ohci_urb_enqueue,
    .urb_dequeue =          ohci_urb_dequeue,
    .endpoint_disable =     ohci_endpoint_disable,
    /*
    * scheduling support
    */
    .get_frame_number =     ohci_get_frame,
    /*
    * root hub support
    */
    .hub_status_data =      ohci_hub_status_data,
    .hub_control =          ohci_hub_control,
#ifdef CONFIG_PM
    .bus_suspend =          ohci_bus_suspend,
    .bus_resume =           ohci_bus_resume,
#endif
    .start_port_reset = ohci_start_port_reset,
};
```

<!-- cn PDF p.58; unit 328 -->

CN・PDF p.58・#328**

```text
rk3399:/sys/kernel/debug/fe380000.usb # ls
async bandwidth periodic registers

rk3399:/sys/devices/platform/fe380000.usb # ls
companion driver_override of_node power     uevent              usb5
driver    modalias        pools   subsystem uframe_periodic_max usbmon
```

<!-- cn PDF p.59; unit 331 -->

CN・PDF p.59・#331**

```text
rk3399:/sys/kernel/debug/usb/ohci/fe3a0000.usb # ls
async periodic registers
```

<!-- cn PDF p.60; unit 342 -->

CN・PDF p.60・#342**

```text
~/src/kernel-4.19/drivers/usb/dwc3$ tree
.
├── core.c              (dwc3 core probe的实现，分配各种资源，初始化控制器，PM runtime 管理)
├── core.h
├── debugfs.c           (dwc3 debugfs调试接⼝的实现)
├── debug.h
├── drd.c               (dwc3 dule role mode/otg mode 动态切换的处理)
├── dwc3-of-simple.c    (dwc3 通⽤平台驱动，实现dwc3的第⼀级dwc3_of_simple_probe，并通过
of_platform_populate 调⽤dwc3 core的第⼆级dwc3_probe)
├── dwc3-pci.c          (pci 总线接⼝的初始化，Rockchip dwc3使⽤AXI总线，不使⽤该驱动⽂件)
├── dwc3-rockchip-inno.c(RK3328/RK3228H专⽤的glue layer，增加了disconnect work的实现)
├── ep0.c               (dwc3 gadget ep0的任务处理)
├── gadget.c            (dwc3 gadget 除ep0外的端点任务处理，中断的⼊⼝函数实现)
├── gadget.h
├── host.c              (dwc3 host资源分配，并通过platform_device_add调⽤xHCI的xhci_plat_probe)
├── io.h
├── Kconfig
```

<!-- cn PDF p.61; unit 343 -->

CN・PDF p.61・#343**

```text
├── Makefile
├── trace.c              (dwc3 trace的实现，基于linux的trace接⼝)
├── trace.h
└── ulpi.c               (ulpi phy接⼝的代码实现，Rockchip dwc3不使⽤ulpi)

~/src/kernel-4.19/drivers/usb/host$ tree
├── xhci.c               (初始化xhci_hc_driver，启动xHCI控制器，管理urb队列等)
├── xhci-dbg.c           (实现打印log的调试函数)
├── xhci-dbgcap.c        (xHCI 硬件模块 debug capability的功能实现，Rockchip 不⽀持)
├── xhci-dbgcap.h
├── xhci-debugfs.c       (xHCI debugfs调试接⼝)
├── xhci-debugfs.h
├── xhci-ext-caps.c      (xHCI extended capability的功能实现，Rockchip 不⽀持)
├── xhci-ext-caps.h
├── xhci.h
├── xhci-hub.c           (xHCI root hub 的控制和状态查询，bus suspend/resume)
├── xhci-mem.c           (xHCI mem 管理，包括分配，初始化，释放等操作)
├── xhci-pci.c           (pci 总线接⼝的初始化，Rockchip xHCI使⽤AXI总线，不使⽤该驱动⽂件)
├── xhci-plat.c          (xHCI 通⽤平台驱动，实现xhci_plat_probe，Rockchip 使⽤该驱动)
├── xhci-plat.h
├── xhci-ring.c          (xHCI transfer/command/event ring 的管理)
├── xhci-trace.c         (xHCI trace的实现，基于linux的trace接⼝)
└── xhci-trace.h
```

<!-- cn PDF p.61; unit 347 -->

CN・PDF p.61・#347**

```text
static const struct hc_driver xhci_hc_driver = {
    .description =      "xhci-hcd",
    .product_desc =     "xHCI Host Controller",
    .hcd_priv_size =    sizeof(struct xhci_hcd *),
    /*
     * generic hardware linkage
     */
    .irq =          xhci_irq,
    .flags =        HCD_MEMORY | HCD_USB3 | HCD_SHARED,
    /*
     * basic lifecycle operations
```

<!-- cn PDF p.62; unit 348 -->

CN・PDF p.62・#348**

```text
     */
    .reset =        NULL, /* set in xhci_init_driver() */
    .start =        xhci_run,
    .stop =         xhci_stop,
    .shutdown =     xhci_shutdown,
    /*
     * managing i/o requests and associated device resources
     */
    .urb_enqueue =      xhci_urb_enqueue,
    .urb_dequeue =      xhci_urb_dequeue,
    .alloc_dev =        xhci_alloc_dev,
    .free_dev =     xhci_free_dev,
    .alloc_streams =    xhci_alloc_streams,
    .free_streams =     xhci_free_streams,
    .add_endpoint =     xhci_add_endpoint,
    .drop_endpoint =    xhci_drop_endpoint,
    .endpoint_reset =   xhci_endpoint_reset,
    .check_bandwidth =  xhci_check_bandwidth,
    .reset_bandwidth =  xhci_reset_bandwidth,
    .address_device =   xhci_address_device,
    .enable_device =    xhci_enable_device,
    .update_hub_device =    xhci_update_hub_device,
    .reset_device =     xhci_discover_or_reset_device,
    /*
     * scheduling support
     */
    .get_frame_number = xhci_get_frame,
    /*
     * root hub support
     */
    .hub_control =      xhci_hub_control,
    .hub_status_data =  xhci_hub_status_data,
    .bus_suspend =      xhci_bus_suspend,
    .bus_resume =       xhci_bus_resume,
    /*
     * call back when device connected and addressed
     */
    .update_device =        xhci_update_device,
    .set_usb2_hw_lpm =  xhci_set_usb2_hardware_lpm,
    .enable_usb3_lpm_timeout =  xhci_enable_usb3_lpm_timeout,
    .disable_usb3_lpm_timeout = xhci_disable_usb3_lpm_timeout,
    .find_raw_port_number = xhci_find_raw_port_number,
};
```

<!-- cn PDF p.63; unit 351 -->

CN・PDF p.63・#351**

```text
console:/sys/kernel/debug/fe800000.dwc3 # ls
ep0in  ep1in  ep2in  ep3in  ep4in  ep5in  ep6out     lsp_dump regdump
ep0out ep1out ep2out ep3out ep4out ep5out link_state mode     testmode

console:/sys/kernel/debug/usb/xhci/xhci-hcd.0.auto # ls
command-ring ports          reg-ext-legsup:00   reg-op
devices      reg-cap        reg-ext-protocol:00 reg-runtime
event-ring   reg-ext-dbc:00 reg-ext-protocol:01
```

<!-- cn PDF p.63; unit 353 -->

CN・PDF p.63・#353**

```text
#RK3399 Type-C0 USB OTG 切换命令
#1.Force host mode
  echo host > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
#2.Force peripheral mode
  echo peripheral > sys/kernel/debug/usb@fe800000/rk_usb_force_mode
```

<!-- cn PDF p.64; unit 355 -->

CN・PDF p.64・#355**

```text
#RK3399 Type-C0 USB OTG 切换命令
#1.Force host mode
  echo host > sys/devices/platform/usb0/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb0/dwc3_mode

#RK1808 USB OTG 切换命令
#1.Force host mode
  echo host > sys/devices/platform/usb/dwc3_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/usb/dwc3_mode
```

<!-- cn PDF p.64; unit 357 -->

CN・PDF p.64・#357**

```text
#RK3399 Type-C0 USB OTG 切换命令
#1.Force host mode
  echo host > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-phy@e450/otg_mode
#2.Force peripheral mode
  echo peripheral > sys/devices/platform/ff770000.syscon/ff770000.syscon:usb2-
phy@e450/otg_mode

#其他芯⽚，⽅法类似，只要在 sys/devices/platform 路径下，搜索 otg_mode 节点，然后设置该节点即可。
```

<!-- cn PDF p.64; unit 359 -->

CN・PDF p.64・#359**

```text
#RK3588 Type-C0 USB OTG 切换命令
#⽅式1. [Legacy] 通过 USB PHY 节点切换
#1.Force host mode
  echo host > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fd5d0000.syscon/fd5d0000.syscon:usb2-
phy@0/otg_mode

#⽅式2.[New] 通过 USB 控制器节点切换
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fc000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fc000000.usb/mode

#其他芯⽚，⽅法类似，只要在 sys/ 路径下，搜索 otg_mode 或者 mode 节点，然后设置该节点即可。
```

<!-- cn PDF p.72; unit 413 -->

CN・PDF p.72・#413**

```text
&usbdrd_dwc3_1 {
        status = "okay";
        dr_mode = "otg";  /* 配置Type-C1 USB控制器为OTG mode */
        extcon = <&fusb1>; /* 注意：extcon 属性要根据实际的硬件电路设计来配置 */
};
```

<!-- cn PDF p.74; unit 427 -->

CN・PDF p.74・#427**

```text
echo none > config/usb_gadget/g1/UDC
echo fe900000.dwc3 > config/usb_gadget/g1/UDC
```

<!-- cn PDF p.77; unit 435 -->

CN・PDF p.77・#435**

```text
echo usb2 > /sys/bus/usb/drivers/usb/unbind
echo usb2 > /sys/bus/usb/drivers/usb/bind
```

<!-- cn PDF p.78; unit 437 -->

CN・PDF p.78・#437**

```text
1. kill uvc_app #杀掉 uvc 应⽤
2. rm -rf /sys/kernel/config/usb_gadget/rockchip/configs/b.1/f* #移除已绑定的usb func
3. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/unbind #remove usb 控制器
4. echo ffd00000.dwc3  > /sys/bus/platform/drivers/dwc3/bind #probe usb 控制器
5. cd /sys/kernel/config/usb_gadget/rockchip/configs/b.1 #绑定 usb function
   ln -s ../../functions/rndis.gs0 f1
   ln -s ../../functions/uvc.gs6/ f2
6. echo ffd00000.dwc3 > /sys/kernel/config/usb_gadget/rockchip/UDC #使能 usb 控制器连接
7. restart uvc_app #启动 uvc 应⽤
```

<!-- cn PDF p.79; unit 445 -->

CN・PDF p.79・#445**

```text
arch/arm64/boot/dts/rockchip/rk3588-android.dtsi
chosen: chosen {
    bootargs = "earlycon=uart8250,mmio32,0xfeb50000 console=ttyFIQ0
irqchip.gicv3_pseudo_nmi=0 rcupdate.rcu_expedited=1 rcu_nocbs=all
usbcore.autosuspend=-1";
};
```

<!-- cn PDF p.79; unit 449 -->

CN・PDF p.79・#449**

```text
diff --git a/drivers/usb/core/hub.c b/drivers/usb/core/hub.c
```

<!-- cn PDF p.80; unit 450 -->

CN・PDF p.80・#450**

```text
index fc7d6cdacf16..df8e69e60aaf 100644
--- a/drivers/usb/core/hub.c
+++ b/drivers/usb/core/hub.c
@@ -41,6 +41,8 @@
 #define USB_VENDOR_GENESYS_LOGIC               0x05e3
 #define USB_VENDOR_SMSC                                0x0424
 #define USB_PRODUCT_USB5534B                   0x5534
+#define USB_VENDOR_CYPRESS                     0x04b4
+#define USB_PRODUCT_CY7C65632                  0x6570
 #define HUB_QUIRK_CHECK_PORT_AUTOSUSPEND       0x01
 #define HUB_QUIRK_DISABLE_AUTOSUSPEND          0x02

@@ -5697,6 +5699,11 @@ static const struct usb_device_id hub_id_table[] = {
       .idProduct = USB_PRODUCT_USB5534B,
       .bInterfaceClass = USB_CLASS_HUB,
       .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
+    { .match_flags = USB_DEVICE_ID_MATCH_VENDOR
+                   | USB_DEVICE_ID_MATCH_PRODUCT,
+      .idVendor = USB_VENDOR_CYPRESS,
+      .idProduct = USB_PRODUCT_CY7C65632,
+      .driver_info = HUB_QUIRK_DISABLE_AUTOSUSPEND},
```

<!-- cn PDF p.82; unit 477 -->

CN・PDF p.82・#477**

```text
include/linux/usb/quirks.h
drivers/usb/core/quirks.c

/* Lists of quirky USB devices */
static const struct usb_device_id usb_quirk_list[] = {
        { USB_DEVICE(0x0204, 0x6025), .driver_info = USB_QUIRK_RESET_RESUME },
        { USB_DEVICE(0x21c4, 0x0cd1), .driver_info = USB_QUIRK_NO_LPM },
};

static const struct usb_device_id usb_interface_quirk_list[] = {
        { USB_VENDOR_AND_INTERFACE_INFO(0x046d, USB_CLASS_VIDEO, 1, 0),
          .driver_info = USB_QUIRK_RESET_RESUME },
};
```

<!-- cn PDF p.83; unit 478 -->

CN・PDF p.83・#478**

```text
static const struct usb_device_id usb_endpoint_ignore[] = {
        { USB_DEVICE_INTERFACE_NUMBER(0x06f8, 0xb000, 5), .driver_info = 0x01 },
};
```

<!-- cn PDF p.83; unit 480 -->

CN・PDF p.83・#480**

```text
include/linux/usb_usual.h
drivers/usb/storage/unusual_devs.h   /* Driver for USB Mass Storage compliant devices */
drivers/usb/storage/unusual_uas.h    /* Driver for USB Attached SCSI devices - Unusual
Devices File */

/* Example of USB Mass Storage unusual device */
UNUSUAL_DEV(0x0951, 0x1697, 0x0100, 0x0100,
                    "Kingston",
                    "DT Ultimate G3",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_NO_WP_DETECT)

/* Example of USB Attached SCSI unusual device */
UNUSUAL_DEV(0x0b05, 0x1932, 0x0000, 0x9999,
                    "ASUS",
                    "External HDD",
                    USB_SC_DEVICE, USB_PR_DEVICE, NULL,
                    US_FL_IGNORE_UAS)
```

<!-- cn PDF p.90; unit 540 -->

CN・PDF p.90・#540**

```text
dev_mount udisk /mnt/udisk 1 /devices/platform/usb20_Host/usb2
```

## 元のベクトルフロー図 {#original-vector-flow-diagrams}

各図は、編集可能な本文の置換としてではなく、2つの元のPDFページフラグメントとして保持されます。 VBUS: デバイスホットプラグ → VBUS 電圧変更 → GPIO 割込み → 逆に GPIO をチェックします。 低速EXTCON_USBを送出します。 PHYは、高動を設定し、最新の割込みスケジュールotg_sm_work;充電器の検出; PHYを再開; DPをプルアップし、列挙します。 高いは、EXTCON_USB 偽物を送ります; PHY は低げたセット; コントローラーの切断の中断; ガジェットの切断コールバック; PHY を中断して下さい; 終わり。 ID: OTGケーブルホットプラグ → ID GPIO割込み 低速、EXTCON_USB_HOST True を送信します。 PHY は IDDIG を低く設定します。 コントローラ ID が停止します。 ホストの初期化; VBUS の調整を有効にします。 高いは、EXTCON_USB_HOSTの偽物を送ります; PHYはIDDIGを高く置きます; コントローラーIDの上昇端の中断; 装置初期化; VBUSの調整装置を無効にして下さい; 終わり。

![オリジナルベクターフロー図・EN PDF p.70](/docs/rockchip-linux-usb/assets/en-p070-flow.webp)

![オリジナルベクターフロー図・EN PDF p.71](/docs/rockchip-linux-usb/assets/en-p071-flow.webp)

![オリジナルベクターフロー図・EN PDF p.72](/docs/rockchip-linux-usb/assets/en-p072-flow.webp)

![オリジナルベクターフロー図・EN PDF p.73](/docs/rockchip-linux-usb/assets/en-p073-flow.webp)

## 完全な中国V2.4.0 VID/PIDのテーブル {#complete-chinese-v240-vidpid-tables}

これらは、古い英語の§6.3テーブルを補います。 PIDをコピーすると、不本意によって解決されないように保持されます。 出典:中国PDFpp.73–74。

| USB機能 | VID | PID | 注意事項 |
| --- | --- | --- | --- |
| UMS | 0x2207 | 0x0000 | Linux SDK の大量ストレージ |
| MTP | 0x2207 | 0x0001 | Android Q + Kernel 4.4以降 SDK、Linux SDK |
| PTP | 0x2207 | 0x0002 | Android Q + Kernel 4.4以降 SDK |
| RNDIS | 0x2207 | 0x0003 | アンドロイド/Linux SDK |
| MIDI | 0x2207 | 0x0004 | アンドロイドSDK |
| UVC | 0x2207 | 0x0005 | アンドロイドSDK |
| ADB | 0x2207 | 0x0006 | アンドロイド/Linux SDK |
| MTP | 0x2207 | 0x0007 | Android Q + カーネル 4.19 と新しい SDK |
| PTP | 0x2207 | 0x0008 | Android Q + カーネル 4.19 と新しい SDK |
| NTB | 0x2207 | 0x0009 | 次世代コンピュートスティックの新発売 |
| UMS,ADB | 0x2207 | 0x0010 | カーネル 3.10 以降 SDK |
| UMS | 0x2207 | 0x0010 | UボットUMS |
| MTP,ADB | 0x2207 | 0x0011 | Android Q + カーネル4.4 以降 SDK、Linux SDK の |
| PTP,ADB | 0x2207 | 0x0012 | Android Q + カーネル4.4 以降 SDK |
| RNDIS,ADB | 0x2207 | 0x0013 | アンドロイドSDK |
| MIDI,ADB | 0x2207 | 0x0014 | アンドロイドSDK |
| UVC,ADB | 0x2207 | 0x0015 | アンドロイドSDK UVC複合装置 |
| UVC、ADB [UAC、RNDIS] | 0x2207 | 0x0016 | Linux SDK UVCコンポジットデバイス |
| MTP,ADB | 0x2207 | 0x0017 | Android Q + カーネル 4.19 と新しい SDK |
| PTP,ADB | 0x2207 | 0x0018 | Android Q + カーネル 4.19 と新しい SDK |
| UMS,ADB | 0x2207 | 0x0018 | Linux SDK のリリース |
| NTB | 0x2207 | 0x0018 | 通勤棒 NPU の移動橋 |
| NTB [RNDIS,HID] の検索結果 | 0x2207 | 0x0019 | 次世代コンプットスティックUSB複合装置向け |
| DFU | 0x2207 | 0x0107 | UボットUSBデバイスファームウェアアップデート |
| クロワスブ | 0x2207 | xxxxxx/0x2xxx/0x3xxx | ファームウェアのダウンロードのためのMASKROM/LOADER装置 |
| ACCESSORY | 0x18d1 | 0x2d00 | Googleで定義 |
| ACCESSORY,ADB | 0x18d1 | 0x2d01 | Googleで定義 |

| USB機能 | VID | PID |
| --- | --- | --- |
| MSC | 0x2207 | 0x0000/0x0010 |
| MTP | 0x2207 | 0x0001 |
| ADB | 0x2207 | 0x0006/0x0011 |
| UVC | 0x2207 | 0x0016 |
| MASKROM | 0x2207 | xxxxxx/0x2xxx/0x3xxx |
| LOADER | 0x2207 | xxxxxx/0x2xxx/0x3xxx |

## ソースのプロセで埋め込まれたコマンドのコピー可能なフォーマット {#copyable-formatting-of-commands-embedded-in-source-prose}

これらのコマンドは通常のPDFのプロスに表示され、引数を変更することなくコピー可能なコードとして再現されます。 実際の SoC にパスプレースホルダーを適応させます。 なしの実行

```text
echo host > /sys/devices/platform/[u2phy dev name]/otg_mode
echo peripheral > /sys/devices/platform/[u2phy dev name]/otg_mode
echo otg > /sys/devices/platform/[u2phy dev name]/otg_mode
```

```text
echo 1 > /sys/devices/platform/[u2phy dev name]/otg_mode
echo 2 > /sys/devices/platform/[u2phy dev name]/otg_mode
echo 0 > /sys/devices/platform/[u2phy dev name]/otg_mode
```

```text
echo disconnect > /sys/class/udc/ffd00000.dwc3/soft_connect
echo host > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode
```

```text
echo peripheral > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode
echo connect > /sys/class/udc/ffd00000.dwc3/soft_connect
```

```text
echo otg > /sys/devices/platform/ff4c0000.usb2-phy/otg_mode
echo connect > /sys/class/udc/ffd00000.dwc3/soft_connect
```

```text
echo u2 > /sys/kernel/debug/[phy name]/u3phy_mode
```

```text
echo u3 > /sys/kernel/debug/[phy name]/u3phy_mode
```

```text
echo 0xffff > /sys/module/uvcvideo/parameters/trace
echo 1 > /sys/module/usbcore/parameters/usbfs_snoop
```

```text
for i in $(find /sys -name control | grep usb);do echo on > $i;echo "echo on > $i";done;
```

{% endraw %}
<!-- render160-part-12 -->
