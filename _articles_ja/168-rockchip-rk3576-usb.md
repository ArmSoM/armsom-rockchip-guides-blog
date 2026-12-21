---
title: RK3576 USBの開発者ガイド:ハードウェア、PHY力、DTSおよびタイプC
description: 'RK3576 USB 開発者ガイド: ハードウェア、PHY 力、DTS および Type-C · CN V1.1.0/EN V1.2.0'
excerpt: RK3576 USBの開発者ガイド:ハードウェア、PHY力、DTSおよびタイプC
translation_key: 168-rockchip-rk3576-usb
slug: 168-rockchip-rk3576-usb
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
products: []
tags:
- ArmSoM
- Rockchip
- RK3576
- USB
- タイプC
- PHY
- DTS
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

プラットフォーム参照:RK3576(CN V1.1.0 / EN V1.2.0)、カーネルベースラインLinux-6.1の完全ベンダーUSB材料。 コントローラ/PHYハードウェア、電源、インターフェースオプション、DTS設定を製品固有のUSB開発用に説明しています。 マッチングArmSoM基板とSDK/BSPの確認がされていないため、ハードウェア検証は行いません。 回路図、SoC/kernel、ドライバパッチ、PHYサプライ、GPIO、PDコントローラ、ポート配線を確認します。 電源テーブル、コマンド、信号例は、ArmSoM測定ではなく、ベンダー材料です。 ZHは中国資源の図を使用します;EN/RU/DEは英語の源図を使用します。 ソースの相違と一意のコードは、無声に混合されていない保存されます。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux/kernel)

<!-- en PDF p.5; unit 0 -->

## 1. . RK3576 USBのコントローラーおよびPHYの紹介 {#1-rk3576-usb-controller-and-phy-introduction}

<!-- en PDF p.5; unit 1 -->

RK3576は2つの独立したUSB 3.1 OTGのコントローラー、2独立したUSB 2.0 PHYs、1 USB 3.1/DPのコンボPHYおよび1 USB 3.1/SATA/PCIeのコンボPHYを支えます。 USBコントローラーの詳しい特性については、RK3576 TRM を参照してください。 RK3576 USB は、以下の機能を追加しました。

<!-- en PDF p.5; unit 2 -->

1. OTG0/1サポートMMUは、USBのコントローラーのハードウェアが4Gを越えてメモリ スペースにアクセスすることを可能にします;

<!-- en PDF p.5; unit 3 -->

2. OTG1は、キャッシュの一貫性を確保するためにCCIをサポートしており、CPUがキャッシュのフラッシュ操作を実行する必要はありません(OTG0はこれをサポートしていません)。

<!-- en PDF p.5; unit 4 -->

3. OTG0 DP/DMはUART/JTAGと多重化し、SDKはデフォルトでこの機能を可能にします。これはRK USBをDEBUGのアダプター板に使用することを要求します。 注意:

<!-- en PDF p.5; unit 5 -->

1. USB 3.1 Gen1の物理的な層の移動率は5Gbpsであり、USB 2.0の物理的な層の移動率は480Mbpsです;

<!-- en PDF p.5; unit 6 -->

2. USB 3.1/DP のコンボ PHY は 4 つの車線を、同時に USB 3.1 + DP 2 車線を支えることができます支えます;

<!-- en PDF p.5; unit 7 -->

3. 使用法の制限: USB 3.1/SATA/PCIe のコンボ PHY は 1 つの働くモードを時だけ支えます、USB 3.1 インターフェイスが SATA/PCIe インターフェイスと相互に排他的であることを意味します。 表1 RK3576 USBコントローラーとPHYの接続関係

<!-- en PDF p.5; unit 8 -->

| USBインターフェイス名(回路図) | USB のコントローラー | USB の PHY |
| --- | --- | --- |
| USB OTG0の | OTG0 (DWC3&xHCI) | USB3.1/DPのコンボフィー+ USB2.0 PHY0 |
| USB OTG1の | OTG1 (DWC3&xHCI) | USB3.1/SATA/PCIeコンボPHY1 + USB2.0 PHY1 |

<!-- en PDF p.5; unit 9 -->

RK3576 USB コントローラーとチップ側の USB データ伝送のピン通信は、以下の表2に示されます。 表2 RK3576 USBのコントローラーおよびUSB Pinのフィート間の対応

<!-- en PDF p.6; unit 10 -->

| USB のコントローラー/ピン フィート | RK3576 USBのデータ ピン |
| --- | --- |
| USB 3.1 OTG0 | USB2_OTG0_DP/USB2_OTG0_DM, USB3_OTG0_SSRX1P/USB3_OTG0_SSRX1N, USB3_OTG0_SSTX1P/USB3_OTG0_SSTX1N, USB3_OTG0_SSRX2P/USB3_OTG0_SSRX2N, USB3_OTG0_SSTX2P/USB3_OTG0_SSTX2N, |
| USB 3.1 OTG1 | USB2_OTG1_DP/USB2_OTG1_DM, USB3_OTG1_SSTXP/USB3_OTG1_SSTXN, USB3_OTG1_SSRXP/USB3_OTG1_SSRXN, |

<!-- en PDF p.6; unit 11 -->

RK3576 USB コントローラーと PHY の内部接続関係、および対応する一般的な USB 物理的なインターフェイスは、図 1 で示されます。

<!-- en PDF p.6; unit 12 -->

![英語版テクニカルフィギュア・PDF p.6](/docs/rockchip-rk3576-usb/assets/en-p006-figure-01.webp)

<!-- en PDF p.6; unit 13 -->

図1 RK3576 USBコントローラーとPHY接続ノートの回路図:

<!-- en PDF p.6; unit 14 -->

1. RK3576 USB がサポートするインタフェースの種類は、図1 で説明する Type-C/A USB インターフェイスタイプに制限されず、Type-C USB 2.0/3.1、Type-A USB 2.0/3.1、Micro USB 2.0/3.1 など、すべての一般的な USB インターフェイスをサポートすることもできます。 異なるUSB回路設計とインタフェースタイプに適応するために、Linux-6.1カーネルUSBドライバはソフトウェア対応であり、開発者は、製品USBハードウェア回路に応じてLinux USB DTSを正しく設定して、対応するUSBインターフェイス機能を有効にする必要があります。 詳細なUSB DTS設定方法は、RK3576 USB DTSの設定を参照してください。

<!-- en PDF p.6; unit 15 -->

2. 特別な使用法の制限:OTG1/PCIe1/SATA1のコントローラー バス アクセスは相互に排他的です;PCIe1かSATA1がハードウェア回路設計で使用されていれば、OTG1 USB2およびUSB3機能は使用できません。

<!-- en PDF p.7; unit 16 -->

## 2. . RK3576 USB Config 地図 {#2-rk3576-usb-config-map}

<!-- en PDF p.7; unit 17 -->

独立した2つのUSBコントローラー RK3576 下記の図2～4に示すように、各種製品形態に対応できます。 パソコン OTG0 5つのハードウェア回路設計をサポート:Config0: Type-C0 USB3.1 OTG0 DP機能 Config1:USB 2.0 OTG0 + DP 4 x レーン(スワップオフ) Config2: USB 2.0 OTG0 + DP 4 x レーン(スワップオン) Config3: USB 3.1 OTG0 + DP 2 x レーン(スワップオン) Config4: USB 3.1 OTG0 + DP 2 x レーン(スワップオフ) USB OTG1 2つのハードウェア回路設計をサポートしています:Config0:USB 2.0のみ OTG1 Config1: USB 3.1 の OTG1 より詳細なUSB設定マップについては、USB/DP Configure Map セクションを参照してください。 RK3576 SDK EVBリファレンス回路図 注意:

<!-- en PDF p.7; unit 18 -->

1. USB 2.0/3.1 OTG1はPCIe1/SATA1と同時に使用できません。

<!-- en PDF p.7; unit 19 -->

2. USBDP Swap on/off の設定のための車線の対応は次のとおりです。 スワップオフ: Lane0/1/2/3 TxData マッピングを Lane0/1/2/3_TXDP/N スワップオン: Lane0/1/2/3 TxData マッピングを Lane2/3/0/1_TXDP/N

<!-- en PDF p.7; unit 20 -->

![英語版テクニカルフィギュア・PDF p.7](/docs/rockchip-rk3576-usb/assets/en-p007-figure-01.webp)

<!-- en PDF p.7; unit 21 -->

図2 RK3576 USBパスマップ

<!-- en PDF p.8; unit 22 -->

![英語版テクニカルフィギュア・PDF p.8](/docs/rockchip-rk3576-usb/assets/en-p008-figure-01.webp)

<!-- en PDF p.8; unit 23 -->

図3 RK3576 OTG0 USBDPパスマップ

<!-- en PDF p.8; unit 24 -->

![英語版テクニカルフィギュア・PDF p.8](/docs/rockchip-rk3576-usb/assets/en-p008-figure-02.webp)

<!-- en PDF p.8; unit 25 -->

図4 RK3576 OTG1 MULTI PHYパスマップ

<!-- en PDF p.8; unit 26 -->

## 3. . RK3576 USBハードウェア回路設計 {#3-rk3576-usb-hardware-circuit-design}

<!-- en PDF p.8; unit 27 -->

このセクションでは、RK3576 USB が実用的なアプリケーションでサポートできるさまざまなハードウェア回路設計スキームを主に概説しています。 RK3576 がサポートできるインタフェースは以下の通りです。USB30/DP1.4 MULTI0 USB30/PCIE2.0/SATA30 MULTI1

<!-- en PDF p.9; unit 28 -->

### 3.1 USBのコントローラーの電源およびパワー消費量 {#31-usb-controller-power-supply-and-power-consumption}

<!-- en PDF p.9; unit 29 -->

経営管理

<!-- en PDF p.9; unit 30 -->

RK3576 USB のコントローラーは VD_LOGIC によって動力を与えられる。 また、チップはUSBコントローラー用に設計された専用のパワードメインを持っています。 USB3.1 OTG0はPD_USBにあります。 USB3.1 OTG1はPD_PHPにあります。 実用的な使用シナリオでは、Linux USB コントローラー ドライバーは USB インターフェイスの動作条件に基づいて USB コントローラーの PD を動的に転換します。Linux PM のランタイム メカニズムを使用して USB のコントローラーの電力消費を減らすためです。 システムの2番目のレベルのスタンバイを入ると、最適な消費電力を実現するために、ソフトウェアはUSBコントローラーのすべてのPDを強制的にシャットダウンします。 そのため、実際の製品アプリケーションシナリオでは、第二レベルのスタンバイ中にUSBコントローラーのレジスタの動作状態を維持する必要がある場合は、device_init_wakeupはUSBコントローラードライバーで呼び出される必要があります。USBコントローラーのPDが2番目のレベルのスタンバイ時にシャットダウンされるのを防ぐ必要があります。 USB コントローラーの消費電力制御戦略は以下の通りです。

<!-- en PDF p.9; unit 31 -->

1. 未使用のUSBコントローラーの場合、対応するコントローラー DTS ノードは無効に設定する必要があります。

<!-- en PDF p.9; unit 32 -->

2. カーネルが有効になっているUSBコントローラーでは、カーネルUSBドライバは既にUSBコントローラーのAuto Stopの機能をサポートしています(USB HOSTインターフェイスが外部デバイスに接続されていない場合、コントローラは自動的にサスペンションの低電力状態に入力します)。そのため、開発者はUSBコントローラーの動的電力管理をデバッグする必要はありません。

<!-- en PDF p.9; unit 33 -->

### 3.2 USB PHY電源とパワー消費量管理 {#32-usb-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.9; unit 34 -->

#### 3.2.1 USB 2.0 PHY の電源およびパワー消費量管理 {#321-usb-20-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.9; unit 35 -->

RK3576は2つの独立したUSB 2.0 PHYsを支えます。 内部的に、すべてのUSB 2.0 PHYはVD_USBPHYに属し、すべてのUSB 2.0 PHYsは、以下の図5に示すように、3つの外部電源ソースを共有します。 そのため、システム運用中では、ハードウェアの電源をOFFしPDを閉じるだけでUSB 2.0 PHYの消費電力を削減することはできません。

<!-- en PDF p.9; unit 36 -->

![英語版テクニカルフィギュア・PDF p.9](/docs/rockchip-rk3576-usb/assets/en-p009-figure-01.webp)

<!-- en PDF p.9; unit 37 -->

図5 USB 2.0 PHY電源

<!-- en PDF p.10; unit 38 -->

USB 2.0 PHY の電源電圧が指定された最大値を超えたり、指定した最小値の下落を下回る場合は、実際の回路では、異常な USB 接続を引き起こす可能性があることに注意する必要があります。 表3 USB 2.0 PHYの電源電圧条件

<!-- en PDF p.10; unit 39 -->

| 供給電圧 | 最小限 | ノーマル | マックス | ユニット |
| --- | --- | --- | --- | --- |
| USB2_OTG_DVDD_0V75 | 0.6975 | 0.75 | 0.825 | V |
| USB2_OTG_AVDD_1V8 | 1.674 | 1.8 | 1.98 | V |
| USB2_OTG_AVDD_3V3 | 3.069 | 3.3 | 3.63 | V |

<!-- en PDF p.10; unit 40 -->

USB 2.0 PHYのパワー消費量制御戦略は次のとおりです。

<!-- en PDF p.10; unit 41 -->

1. ファームウェアのダウンロード機能をサポートするため、Metrom USB で 3 つの電源が正常であることを確認する必要があります。

<!-- en PDF p.10; unit 42 -->

2. システムの電源がオンになったら、すべてのUSB 2.0 PHYはデフォルトでノーマルモードです。 ソフトウェアは、U-Boot SPLフェーズ(SDKが既にサポートされています)の間にUSB 2.0 PHY1/PHY2/PHY3を最低の電力消費IDDQモードに構成し、システムに入ると、カーネルUSBドライバは、アプリケーション要件に応じてIDDQモードを終了するために、対応するUSB 2.0 PHYを設定します。

<!-- en PDF p.10; unit 43 -->

3. カーネルが有効になっているUSB 2.0 PHY では、カーネル USB 2.0 PHY ドライバーは PHY 上で動的電力消費制御を自動的に実行します。 デバイスが検出されると、USB 2.0 PHYを通常モードに自動的に設定し、デバイスが検出されないと、USB 2.0 PHYをサスペンドモードに自動的に設定します。異なる作業モードでUSB 2.0 PHYの消費電力データは、以下の表4で示されます。 表4 USB 2.0 PHYのパワー消費量データ(単一USB 2.0 PHYの消費電力のための統計学)

<!-- en PDF p.10; unit 44 -->

| 供給電圧 | 読み書きデータ | ダイナミックスペンド | 無効な PHY | 二次スタンバイ | ユニット |
| --- | --- | --- | --- | --- | --- |
| USB20_DVDD_0V75 | 8.9 | 2.8 | 0.05 | 0 | mA |
| USB20_AVDD_1V8 | 8.6 | 3.34 | 0.05 | 0 | mA |
| USB20_AVDD_3V3 | 2.5 | 0.14 | 0.05 | 0 | mA |

<!-- en PDF p.10; unit 45 -->

注:

<!-- en PDF p.10; unit 46 -->

1. 読み書きデータの消費電力のテストシナリオ: U2 ディスクでデータをコピーする PHY はノーマルモードです。

<!-- en PDF p.10; unit 47 -->

2. 動的サスペンドパワー消費量のテストシナリオ: USB 2.0 PHY DTS が有効であるが、USB 周辺機器が接続されていない、PHY はサスペンドモードです。

<!-- en PDF p.10; unit 48 -->

3. PHY の無効な電力消費のテスト シナリオ: USB 2.0 PHY DTS は無効にしましたり、PHY は IDDQ モードにあります;

<!-- en PDF p.10; unit 49 -->

4. 二次スタンバイ電力消費のテストシナリオ:USBの3つの電源ソース<!-- en PDF p.10;ユニット50 - > 2.0 PHYがオフになっています。

<!-- en PDF p.11; unit 51 -->

#### 3.2.2 USB 3.1 PHY の電源およびパワー消費量管理 {#322-usb-31-phy-power-supply-and-power-consumption-management}

<!-- en PDF p.11; unit 52 -->

RK3576はUSB 3.1のコンボのPHYsの2つのタイプを支えます:

<!-- en PDF p.11; unit 53 -->

1. USB 3.1/DPのコンボPHY

<!-- en PDF p.11; unit 54 -->

2. USB 3.1/PCIe/SATA のコンボ PHY これらの 2 つの USB 3.1 のコンボ PHY のための電源およびパワー消費量制御方法は異なり、次は別に記述されます。

<!-- en PDF p.11; unit 55 -->

##### 3.2.2.1 USB 3.1/DP のコンボ PHY {#3221-usb-31dp-combo-phy}

<!-- en PDF p.11; unit 56 -->

RK3576 USB3.1 OTG0はUSB 3.1/DPのコンボPHYを利用します。 内部的にチップ内のUSB 3.1/DPコンボPHYはVD_USBDPPHY (生きている)に属し、外部に図6で示すように2つの独立した電源源があります。

<!-- en PDF p.11; unit 57 -->

![英語版テクニカルフィギュア・PDF p.11](/docs/rockchip-rk3576-usb/assets/en-p011-figure-01.webp)

<!-- en PDF p.11; unit 58 -->

図6 RK3576 USBDPのコンボPHYの電源表5 USB 3.1/DPのコンボPHYの電源電圧条件

<!-- en PDF p.11; unit 59 -->

| 電源供給 | 最小限 | ノーマル | マックス | ユニット |
| --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 0.8075 | 0.85 | 0.8925 | V |
| VDDH_1V8 | 1.71 | 1.8 | 1.89 | V |

<!-- en PDF p.11; unit 60 -->

USB 3.1/DPのコンボPHYのパワー消費量制御の作戦は次としてあります:

<!-- en PDF p.11; unit 61 -->

1. システムの電源がオンになった後、USBDP PHYは最も低い電力消費の初期化状態にあります;

<!-- en PDF p.11; unit 62 -->

2. USBDPをサポートするシナリオでは、カーネルUSBDP PHYドライバが自動的にPHY上で動的電力消費制御を実行します。 デバイスが検出されると、USBDP PHYをP0状態に自動的に設定します。 デバイスが検出されない場合、USBDP PHYをP3状態(Type-Aインタフェースの場合)に自動的に設定するか、または状態をリセットする(Type-Cインターフェイスの場合)。

<!-- en PDF p.11; unit 63 -->

3. USBDP(つまり、USB3.1 や DP が使用されていない) を使用していないシナリオでは、USBDP PHY の電源は、プロジェクト要件に応じて、通常の電力または切断電力に設計できます。 詳細は、(1) USB3.1ファームウェアのダウンロード機能が必要である場合、USBDP PHYの電源は通常電源が必要です。 (2) USB3.1ファームウェアのダウンロード機能が不要の場合、外部に<!---- en PDF p.12を切断することをお勧めします。 64 --> USBDP PHYの電源への電力、しかし、DTS構成は変更する必要があります。 詳細は、USB PHY電源無効DTS構成を参照してください。 (3) USB3.1ファームウェアのダウンロード機能が要求されていない場合、USBDP PHYの電源は通常、無効にUSBDP PHY DTSノードを設定することを推奨しています。つまり、PHYは最も低い電力消費で初期化されていない状態にあることを意味します。表6 USB 3.1/DPコンボ PHYパワー消費データ

<!-- en PDF p.12; unit 65 -->

| 電源供給 | 読み書きデータ | ダイナミックな睡眠 | 無効な PHY | L2スタンバイ | ユニット |
| --- | --- | --- | --- | --- | --- |
| VDD_0V85/VDDA_0V85 | 101.6 | 5 | 2 | 0 | mA |
| VDDH_1V8 | 29 | 0 | 0 | 0 | mA |

<!-- en PDF p.12; unit 66 -->

注:

<!-- en PDF p.12; unit 67 -->

1. 読み書きデータのパワー消費テストシナリオ: U3 ディスクからデータをコピーする PHY は P0 状態にある。

<!-- en PDF p.12; unit 68 -->

2. 動的睡眠のためのパワー消費テストシナリオ: タイプCインターフェイス、接続されるUSB装置無し、PHYはリセット状態にあります;

<!-- en PDF p.12; unit 69 -->

3. PHY のパワー消費テストシナリオ: PHY の DTS ノードは無効に構成され、PHY は初期化されていない状態にあり、この状態では消費電力が最も低い。

<!-- en PDF p.12; unit 70 -->

4. L2スタンバイの消費電力テストシナリオ: PHYの電源がオフになっている。 USBDP PHYを無効にするカーネルメソッドは次のとおりです。

<!-- en PDF p.12; unit 71 -->

```text
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};
```

<!-- en PDF p.12; unit 72 -->

##### 3.2.2.2 USB 3.1/PCIe/SATAのコンボのPHY {#3222-usb-31pciesata-combo-phy}

<!-- en PDF p.12; unit 73 -->

RK3576 USB3.1 OTG1はUSB3.1/PCIe/SATAのコンボPHY1を利用します。 内部的にチップ内のPHYはPD_BUS (生きている)に属し、外部に図で示すように2つの独立した電源源があります <!-- en PDF p.12; ユニット74 --> 7.

<!-- en PDF p.13; unit 75 -->

![英語版テクニカルフィギュア・PDF p.13](/docs/rockchip-rk3576-usb/assets/en-p013-figure-01.webp)

<!-- en PDF p.13; unit 76 -->

図7 RK3576 USB 3.1/PCIe/SATAのコンボのPHYの電源テーブル7 USB 3.1/PCIe/SATAのコンボのPHYの電圧供給の条件

<!-- en PDF p.13; unit 77 -->

| 電源供給 | 最小限 | ノーマル | マックス | ユニット |
| --- | --- | --- | --- | --- |
| AVDD_0V85 | 0.8 | 0.85 | 0.935 | V |
| AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |

<!-- en PDF p.13; unit 78 -->

USB 3.1/PCIe/SATAのコンボPHYのためのパワー消費量制御作戦は次としてあります:

<!-- en PDF p.13; unit 79 -->

1. チップが電源を入れると、USB 3.1/PCIe/SATA Combo PHY はデフォルトで動作状態です。 ソフトウェアは、U-Boot SPLフェーズ中に状態をリセットし、最低消費電力を維持するためにPHYを設定します。 カーネルを入力した後、USB コントローラードライバーは、rockchip_combphy_init() 関数を呼び出すことで PHY のリセットを解放します。

<!-- en PDF p.13; unit 80 -->

2. PHYの動的電力消費制御:コンボPHYがUSBモードで作動するとき、PIPEの状態(P0/P1/P2/P3)は、USBコントローラーハードウェアによって自動的に制御され、動的に異なる作業シナリオに従ってP0/P1/P2/P3状態に入り、出ます。 例えば、USBデバイスがインサートされていない場合、PIPEはP3状態にあります。U3ディスクがインサートされるとP0状態に切り替えます。U3 HUBが接続されているとき、HUBのダウンストリームポートが他のUSB周辺機器に接続されていない限り、PIPE状態は自動的にP3状態に入り、低消費電力を実現します。 USB周辺機器がU3 HUBに差し込まれると、PIPE状態がP0に自動的に切り替えられます。(注記:P0は通常の動作状態であり、P3は消費電力の低い状態です)

<!-- en PDF p.13; unit 81 -->

3. USB 3.1 OTG1/PCIe/SATA インターフェイスが使用されていないことを明らかな場合、対応する Combo PHY は機能しませんが、DTS は設定を変更する必要があります。USB PHY 電源が有効でない DTS 構成を参照してください。

<!-- en PDF p.13; unit 82 -->

4. PHY が動力を与えられた場合、この PHY が使用されていない場合は、対応する PHY DTS ノードは無効化として構成する必要があります。つまり、PHY を最低消費電力でリセット状態に保つことを意味します。 表8 USB 3.1/SATA/PCIeのコンボのPHYのパワー消費量データ

<!-- en PDF p.14; unit 83 -->

| 電源供給 | 読み書きデータ | ダイナミックな睡眠 | 無効な PHY | 第二レベルスタンバイ | ユニット |
| --- | --- | --- | --- | --- | --- |
| AVDD_0V85 | 44.5 | 9.6 | 0.4 | 0 | mA |
| AVDD_1V8 | 5.2 | 0.5 | 0.2 | 0 | mA |

<!-- en PDF p.14; unit 84 -->

注:

<!-- en PDF p.14; unit 85 -->

1. 読み書きデータのパワー消費テストシナリオ: U3 ディスクでデータをコピーする PHY は P0 状態にある。

<!-- en PDF p.14; unit 86 -->

2. 動的睡眠のためのパワー消費テストシナリオ: PHY DTS が有効であるが、USB の周辺機器は接続されません。 PHY は P3 状態にあります。

<!-- en PDF p.14; unit 87 -->

3. PHY の消費電力テストシナリオ: PHY の DTS ノードは無効に、PHY はリセット状態にあるように構成されます。

<!-- en PDF p.14; unit 88 -->

4. パワー消費量テストシナリオ: PHYの電源供給源は両方オフになります。 カーネル内のUSB 3.1/PCIe/SATAコンボ PHY を無効にする方法は次のとおりです。

<!-- en PDF p.14; unit 89 -->

```text
&combphy1_psu {
        status = "disabled";
};
```

<!-- en PDF p.14; unit 90 -->

### 3.3 USBハードウェア回路設計 {#33-usb-hardware-circuit-design}

<!-- en PDF p.14; unit 91 -->

#### 3.3.1 USB2_OTG0_VBUSDETの回路設計 {#331-usb2_otg0_vbusdet-circuit-design}

<!-- en PDF p.14; unit 92 -->

USB2_OTG0_VBUSDETは、USBがデバイスとして動作する際のデバイスの接続と接続を検知するために使われます。 設計検討は以下の通りです。

<!-- en PDF p.14; unit 93 -->

1. 外部タイプCコントローラチップ(FUSB302やHUSB311)をサポートする、タイプCインタフェースでPD機能をサポートする設計については、RK3576 EVB1 Type-C (USB2_OTG0_VBUSDETはVCC_3V3_S0)の回路設計を参照します。 ソフトウェアドライバは、タイプCコントローラチップのCCピンを介してUSBデバイスの接続と切断を検出することができます。

<!-- en PDF p.14; unit 94 -->

2. 外部タイプCコントローラチップ(Type-C USB 2.0のみ、Type-A USB 3.1、マイクロUSB 2.0/3.1)のサポートのないその他の回路設計スキームでは、USB2_OTG0_VBUSDETは従来の電圧ディバイダー回路に従って設計され、USBインターフェイスのVBUSピンに接続されています。 VBUSDETは一定の電源として設計されてはならない(USB HOST機能の必要性がある場合、独立したGPIOまたはPMIC VBUS制御は、他のUSB HOST VBUS制御回路と共有しないで要求される)。

<!-- en PDF p.14; unit 95 -->

3. チップ入力の高レベル電圧範囲 USB2_OTG0_VBUSDET は、 [0.9V ~ 3.3V] である必要があります。

<!-- en PDF p.15; unit 96 -->

#### 3.3.2 マスクローム USB 回路設計 {#332-maskrom-usb-circuit-design}

<!-- en PDF p.15; unit 97 -->

マスロムは、USB3.1を介してファームウェアのダウンロードをサポートしています, USB2.0ファームウェアのダウンロードと後方互換性があります. ハードウェア設計要件は以下の通りです。

<!-- en PDF p.15; unit 98 -->

1. USB 2.0 PHYの電源は、USB 2.0 PHYの電源とパワー消費量管理を参照してください。

<!-- en PDF p.15; unit 99 -->

2. USBDP PHYの電源は、実際のプロジェクト要件に基づいて通常の電源または電源オフの間で選択することができます。詳細は、USB 3.1 PHY電源とパワー消費管理を参照してください。 USB3.1ファームウェアのダウンロードがサポートされている場合は、USBDP PHYの電源が電源を供給する必要があります。 USB3_OTG0_TX1 / RX1はUSBダウンロードポートに接続する必要があります。

<!-- en PDF p.15; unit 100 -->

3. マスロムUSBの列挙は、USB2_OTG0_VBUSDETのレベルに依存しません。

<!-- en PDF p.15; unit 101 -->

4. ファームウェアの書き込みツールの構成手順(1) USB 3.1ファームウェアのダウンロードの機能は、Windowsツールv3.28またはLinuxツールv2.30または新しいバージョンと組み合わせて使用し、手動でファームウェアの書き込みツールのconfig.iniを変更する必要があります。 Windowsツール用のConfig.ini変更:USB3_TRANSFER = TRUE Config.iniのLinuxツールの修正:usb3_transfer_on =真(2)ハードウェア回路設計では、OTG0 USB2だけがサポートされ、USBDP PHYは電源されません(i.e、USB3_OTG0_DP_TX_AVDD0V85、USB3_OTG0_DP_TX_DVDD0V85、 USB3_OTG0_DP_TX_AVDD1V8 これらの3つのルートは動力を与えられたものではない)、ファームウェアの書き込みツールのUSB3機能はオフにする必要があります、そうでなければ、それは故障するためにSomasromファームウェアのダウンロードを引き起こします。

<!-- en PDF p.15; unit 102 -->

#### 3.3.3 USB2の回路設計支持システム ウェイクアップ {#333-usb2-circuit-design-supporting-system-wake-up}

<!-- en PDF p.15; unit 103 -->

USB2はDP/DMを通したシステム ウェイクアップを支え、この機能は次として秒レベルのスタンバイ モードのための特定の電源の条件を備えています:

<!-- en PDF p.15; unit 104 -->

1. USB2 PHY(USB2_OTG_DVDD_0V75、USB2_OTG_AVDD_1V8、USB2_OTG_AVDD_3V3)の3つの外部電源は、電源を残さなければなりません。

<!-- en PDF p.15; unit 105 -->

2. USBインターフェイスのVBUSは引き続きUSB周辺機器に電力を供給しなければなりません。

<!-- en PDF p.15; unit 106 -->

3. RK3576のOSC(OSC_AVDD1V8)の外部電源は、電源を残さなければなりません。

<!-- en PDF p.15; unit 107 -->

4. RK3576のPMUの外部電源は動力を与えられたままでなければなりません;

<!-- en PDF p.15; unit 108 -->

5. RK3576の論理のための外的な電源は動力を与えられたか、または接続解除することができます。 ロジックを切断して、第二レベルのスタンバイモードでの消費電力を削減することをお勧めします。

<!-- en PDF p.16; unit 109 -->

#### 3.3.4 タイプC USB 3.1/DP のフル機能ハードウェア回路 {#334-type-c-usb-31dp-full-function-hardware-circuit}

<!-- en PDF p.16; unit 110 -->

RK3576 EVB1 USB 3.1 OTG0 Type-Cのハードウェア回路設計を例にとらえています。

<!-- en PDF p.16; unit 111 -->

1. Type-C 回路は、外部の Type-C コントローラーチップと組み合わせて、Type-C のフル機能を実現する必要があります(両側の検出、PD 充電交渉、代替モード交渉)。 RK3576は、一般的に使用されるタイプCコントローラチップをサポートすることができます。詳細は、タイプCコントローラチップサポートリストを参照してください。

<!-- en PDF p.16; unit 112 -->

2. ハードウェア回路のリスクを削減しながら、高電圧充電機能をサポートするため、USB2_OTG0_VBUSDETは、タイプCインタフェースのVBUSに接続されてはならない。固定されただけで、最大3.3V(図8と図9に示されているように、USB2_OTG0_VBUSDETはVCC_3V3_S0)に接続されているが、フローティングを解除してはならない。

<!-- en PDF p.16; unit 113 -->

3. USB2_OTG0_IDは、MicroインタフェースタイプのOTG機能にのみ使用され、Type-C回路は使用する必要はありません。フローティングを放置します。

<!-- en PDF p.16; unit 114 -->

4. TYPEC_SBU1/TYPEC0_SBU2 は、DP 代替モードの AUX 通信にのみ使用されます。 AUXのプロトコル要件によると、SBU1/SBU2は、Type-Cの前面と背面のインサートに基づいて、対応するレベルまで引き上げるべきです。 RK3576チップは内部でSBU1/SBU2の自動プルアップを実装していないので、ハードウェア回路(図9のTYPEC_SBU1/TYPEC_SBU2に相当する)で外部に2つのGPIO制御を追加する必要があります。 GPIOのデフォルトのプルアップとプルダウン方法には、GPIOの任意のGPIOが選択できません。 ソフトウェアでは、usbdp_phyノードのプロパティsbu1-dc-gpiosとsbu2-dc-gpiosは適応のために変更する必要があります。

<!-- en PDF p.16; unit 115 -->

5. Type-C USB DTS のソフトウェア構成は、Type-C USB 3.1/DP のフル機能 DTS の構成を参照してください。

<!-- en PDF p.16; unit 116 -->

![英語版テクニカルフィギュア・PDF p.16](/docs/rockchip-rk3576-usb/assets/en-p016-figure-01.webp)

<!-- en PDF p.17; unit 117 -->

図8 RK3576タイプC回路

<!-- en PDF p.17; unit 118 -->

![英語版テクニカルフィギュア・PDF p.17](/docs/rockchip-rk3576-usb/assets/en-p017-figure-01.webp)

<!-- en PDF p.17; unit 119 -->

図9 RK3576タイプCインターフェイス

<!-- en PDF p.17; unit 120 -->

![英語版テクニカルフィギュア・PDF p.17](/docs/rockchip-rk3576-usb/assets/en-p017-figure-02.webp)

<!-- en PDF p.17; unit 121 -->

図10 RK3576タイプC VBUS制御回路

<!-- en PDF p.17; unit 122 -->

#### 3.3.5 Type-C to Type-A USB 3.1/DP ハードウェア回路 {#335-type-c-to-type-a-usb-31dp-hardware-circuit}

<!-- en PDF p.17; unit 123 -->

このソリューションは、別々のType-A USB 3.1インターフェイスとDP(2 x Lane)インターフェースに分割できるRK3576 USB 3.1 OTG0 Type-Cに適用されます。 RK3576 EVB2 Type-Cのハードウェア回路設計をType-A USB 3.1/DPに例として取り込む。

<!-- en PDF p.17; unit 124 -->

1. Type-A USB 3.1 は USB3_OTG0_SSRX1P/N および USB3_OTG0_SSTX1P/N (破片の内部 USBDP PHY の lane0/1 に相当します)、DP が DP_TX_D2P/N および DP_TX_D3P/N を使用する間 (破片の内部 USBDP PHY の lane2/3 に相当する)を利用します;

<!-- en PDF p.17; unit 125 -->

2. USB OTG に、デバイス/HOST として使用されるシナリオがある場合、30KΩ抵抗による Type-A USB インターフェイスの VBUS に接続される USB2_OTG0_VBUSDET が推奨されます。

<!-- en PDF p.17; unit 126 -->

3. 電源は、GPIOで制御するタイプA VBUS(VCC5V0_USB30_HOST0)の電源です。 OTG が Device モードの場合、VBUS 出力がオフになります。 OTG が HOST モードの場合、VBUS 出力がオンになります。 さらに、電圧調整器SGM2590Dの出力電流は、抵抗<!-- en PDF p.18で決定されます。ユニット127 --> OCBピンに接続し、最大電流Ilim(A) = 6612 / RILIM ^ 0.982、図12で示されているように、VBUS出力電流制限は2.3Aです。

<!-- en PDF p.18; unit 128 -->

4. Type-C の対応する DTS の設定は Type-A USB 3.1/DP へ行ってください。Type-C は Type-A USB 3.1/DP DTS の構成に参照してください。 注: 理論的には、ハードウェア回路は、Type-A USB 3.1 および lane0/1 用の lane2/3 を DP で使用するように設計することもできますが、ソフトウェアは、usbdp_phy ノードのプロパティロックチップ、dp-lane-mux をハードウェア設計に適応させる必要があります。

<!-- en PDF p.18; unit 129 -->

![英語版テクニカルフィギュア・PDF p.18](/docs/rockchip-rk3576-usb/assets/en-p018-figure-01.webp)

<!-- en PDF p.18; unit 130 -->

図11 RK3576 Type-A USB 3.1/DP回路

<!-- en PDF p.18; unit 131 -->

![英語版テクニカルフィギュア・PDF p.18](/docs/rockchip-rk3576-usb/assets/en-p018-figure-02.webp)

<!-- en PDF p.18; unit 132 -->

図12 RK3576タイプ-A USB3.1インターフェイス

<!-- en PDF p.19; unit 133 -->

#### 3.3.6 タイプ-CへのタイプA/マイクロUSB 2.0/DPハードウェア回路 {#336-type-c-to-type-amicro-usb-20dp-hardware-circuit}

<!-- en PDF p.19; unit 134 -->

このソリューションは、独立したType-A USB 2.0インターフェイスとDP (4 x Lane)インターフェースに分割できるRK3576 USB 3.1 OTG0 Type-Cに適用されます。 RK3576 TEST2ボードタイプCをType-A USB 2.0/DPハードウェア回路設計に例として取り込む。

<!-- en PDF p.19; unit 135 -->

1. TypeC USBDP PHYの4 xレーンはDPインターフェイスのために完全に使用され、USBはUSBDP PHYを使用しません;

<!-- en PDF p.19; unit 136 -->

2. TypeC USBがHOSTモードにのみ使用される場合、USB2_OTG0_IDとUSB2_OTG0_VBUSDETはフローティングを左にすることができます。

<!-- en PDF p.19; unit 137 -->

3. 電源は、GPIOで制御するタイプA VBUS(VCC5V0_USB2_OTG0)の電源です。 OTG が HOST モードの場合、VBUS 出力がオンになります。 さらに、電圧調整器SGM2590Dには、現在の制限設定も備えています。

<!-- en PDF p.19; unit 138 -->

4. Type-C の対応する DTS の設定は Type-A USB 2.0/DP へ行ってください。Type-C は Type-A/Micro USB 2.0/DP DTS の構成に 参照して下さい。

<!-- en PDF p.19; unit 139 -->

![英語版テクニカルフィギュア・PDF p.19](/docs/rockchip-rk3576-usb/assets/en-p019-figure-01.webp)

<!-- en PDF p.19; unit 140 -->

図13 RK3576 Type-A USB 2.0/DP回路

<!-- en PDF p.20; unit 141 -->

![英語版テクニカルフィギュア・PDF p.20](/docs/rockchip-rk3576-usb/assets/en-p020-figure-01.webp)

<!-- en PDF p.20; unit 142 -->

図14 RK3576タイプ-A /マイクロUSB2インターフェイス

<!-- en PDF p.20; unit 143 -->

#### 3.3.7 タイプA USB3.1 OTG1ハードウェア回路 {#337-type-a-usb31-otg1-hardware-circuit}

<!-- en PDF p.20; unit 144 -->

前述したように、RK3576 USB3.1 OTG0とOTG1のキーの違いは、異なるUSB3 PHYに接続しています。 そのため、RK3576 USB 3.1 OTG1 の非タイプC ハードウェア回路は、USB 3.1 OTG0 USB 回路と同じです。フル機能の Type-C 回路では、 USB3.1スイッチチップ(FUSB340など)と、FUSB302とType-Cインタフェース間でのOTG1とType-Cインタフェースが要求されます。

<!-- en PDF p.20; unit 145 -->

![英語版テクニカルフィギュア・PDF p.20](/docs/rockchip-rk3576-usb/assets/en-p020-figure-02.webp)

<!-- en PDF p.20; unit 146 -->

図15 RK3576 USB3.1 OTG1インターフェイス

<!-- en PDF p.20; unit 147 -->

## 4. . RK3576 USB DTSの設定 {#4-rk3576-usb-dts-configuration}

<!-- en PDF p.20; unit 148 -->

RK3576 USB DTS 構成は下記のものを含んでいます: 破片レベルの USB のコントローラー/PHY DTSI 構成および板レベル DTS 構成。 詳細な設定方法は、以下のカーネルのドキュメントを参照してください。

<!-- en PDF p.21; unit 149 -->

1. カーネル/ドキュメント/デビストツリー/バインド/usb/snps、dwc3.yaml

<!-- en PDF p.21; unit 150 -->

2. カーネル/ドキュメント/デバイスツリー/バインド/コネクタ/usb-connector.yaml

<!-- en PDF p.21; unit 151 -->

3. カーネル/ドキュメント/デビストツリー/バインド/フィ/フィ・ロックチップインノusb2.yaml

<!-- en PDF p.21; unit 152 -->

4. カーネル/ドキュメント/デビストツリー/バインド/フィ/フィ・ロックチップ-usbdp.yaml

<!-- en PDF p.21; unit 153 -->

5. kernel/Documentation/devicetree/bindings/phy/phy/phy-rockchip-naneng-combphy.txt

<!-- en PDF p.21; unit 154 -->

### 4.1 USBチップレベルDTSI構成 {#41-usb-chip-level-dtsi-configuration}

<!-- en PDF p.21; unit 155 -->

RK3576 DTSIファイル内のUSBコントローラーとPHYに関するメインノードは、以下の表に示します。 USB DTSI ノード構成は、USB コントローラーと PHY の共通リソースと属性が含まれているため、開発者が変更を行わないことを推奨します。 対応するDTSIの完全なパスは次のとおりです。 arch/arm64/boot/dts/rockchip/RK3576.dtsiテーブル9は、RK3576 USBインターフェースとUSB DTSノード間の応答

<!-- en PDF p.21; unit 156 -->

| USBインターフェイス名(回路図) | USB のコントローラー DTS ノード | USB PHY DTS ノード |
| --- | --- | --- |
| USB3 OTG0 | usb_drd0_dwc3 | u2phy0 u2phy0_otg usbdp_phy usbdp_phy_u3 |
| USB3 OTG1 | usb_drd1_dwc3 | u2phy1 u2phy1_otg combphy1_psu |

<!-- en PDF p.21; unit 157 -->

USB のコントローラー DTSI ノードは次としてあります:

<!-- en PDF p.21; unit 158 -->

```text
#USB3.1 OTG0 Controller
usb_drd0_dwc3: usb@23000000 {
        compatible = "rockchip,rk3576-dwc3", "snps,dwc3";
        ......
};

#USB3.1 OTG1 Controller
usb_drd1_dwc3: usb@23400000 {
        compatible = "rockchip,rk3576-dwc3", "snps,dwc3";
        ......
};
```

<!-- en PDF p.21; unit 159 -->

USB PHY DTSI ノードは、次のようにします。注記: USB PHY と USB コントローラーは、1対1の対応を持ち、ペアで設定する必要があります。 USB PHYとチップのコントローラー間の内部接続関係については、RK3576 USBコントローラーとPHY導入図1と表9を参照してください。 DTSI ノードでは、対応する USB PHY は、USB コントローラー ノードの「phys」プロパティーを通して関連付けられています。

<!-- en PDF p.22; unit 160 -->

```text
usb2phy_grf: syscon@2602e000 {
        compatible = "rockchip,RK3576-usb2phy-grf", "syscon",
                     "simple-mfd";
        ......

        // USB2.0 PHY0
        u2phy0: usb2-phy@0 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy0_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };

        // USB2.0 PHY1
        u2phy1: usb2-phy@2000 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy1_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };
};

#USB3.1/DP Combo PHY
usbdp_phy: phy@2b010000 {
        compatible = "rockchip,rk3576-usbdp-phy";
        ......
        usbdp_phy_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        usbdp_phy_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/SATA/PCIe PHY1
combphy1_psu: phy@2b060000 {
        compatible = "rockchip,rk3576-naneng-combphy";
        ......
};
```

<!-- en PDF p.23; unit 161 -->

### 4.2 USB 3.1/DP のフル機能 DTS 構成 {#42-usb-31dp-full-function-dts-configuration}

<!-- en PDF p.23; unit 162 -->

arch/arm64/boot/dts/rockchip/rk3576-evb1.dtsiのusbc0インターフェイスのDTS構成を参照して下さい。

<!-- en PDF p.23; unit 163 -->

```text
// USB2.0 PHY Configuration Property "rockchip,typec-vbus-det", indicating support for
hardware designs with Type-C VBUS_DET constantly pulled high
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

// USB3.1/DP PHY, configure properties "sbu1-dc-gpios" and "sbu2-dc-gpios" according to
hardware design
&usbdp_phy {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

// USB3.1 OTG0 Controller
&usb_drd0_dwc3 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

// VBUS GPIO Configuration, controlled by the Type-C controller chip driver
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

// Configure external Type-C controller chip HUSB311
// Configure properties "I2C/interrupts/vbus-supply/usb_con" according to actual hardware
design
&i2c2 {
        status = "okay";

        usbc0: husb311@4e {
                compatible = "hynetek,husb311"; // Note 1
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PA5 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                        usbc0_role_sw: endpoint {
                                remote-endpoint = <&usb_drd0_role_switch>;
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;

                        // Configure charging/supplying capability according to actual
hardware design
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
                                #address-cells = <1>;
                                #size-cells = <0>;

                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&usbdp_phy_orientation_switch>;
                                        };
                                };

                                port@1 {
                                        reg = <1>;
                                        dp_altmode_mux: endpoint {
                                                remote-endpoint =
<&usbdp_phy_dp_altmode_mux>;
                                        };
                                };
                        };
                };
        };
};
```

<!-- en PDF p.25; unit 166 -->

注:HUSB311チップの交換としてFUSB302/AW35615/AW35615チップを使用したソフトウェア変更

<!-- en PDF p.25; unit 167 -->

1. DTS変更:HUSB311のDTS構成に基づく簡単な変更は、以下に示すように十分です。

<!-- en PDF p.25; unit 168 -->

```text
// Configure external Type-C controller chip HUSB311
&i2c2 {
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                ...... // The rest is the same as HUSB311
        };
};
```

<!-- en PDF p.25; unit 169 -->

2. ドライバーソフトウェア変更: スタンバイVBUS電源オフや供給などのさまざまなアプリケーションシナリオをサポートするFUSB302ドライバのirqウェイクアップ機構を変更します。

<!-- en PDF p.25; unit 170 -->

```text
diff --git a/drivers/usb/typec/tcpm/fusb302.c b/drivers/usb/typec/tcpm/fusb302.c
index 77a050cd2e88..72bef94887b4 100644
--- a/drivers/usb/typec/tcpm/fusb302.c
+++ b/drivers/usb/typec/tcpm/fusb302.c
@@ -105,6 +105,7 @@ struct fusb302_chip {
        bool vbus_on;
        bool charge_on;
        bool vbus_present;
+       bool wakeup;
        enum typec_cc_polarity cc_polarity;
        enum typec_cc_status cc1;
        enum typec_cc_status cc2;
@@ -1769,7 +1770,8 @@ static int fusb302_probe(struct i2c_client *client,
                dev_err(dev, "cannot request IRQ for GPIO Int_N, ret=%d", ret);
                goto tcpm_unregister_port;
        }
-       enable_irq_wake(chip->gpio_int_n_irq);
+       chip->wakeup = device_property_read_bool(dev, "wakeup-source");
+       device_init_wakeup(dev, true);
        i2c_set_clientdata(client, chip);

        return ret;
@@ -1788,7 +1790,7 @@ static void fusb302_remove(struct i2c_client *client)
 {
        struct fusb302_chip *chip = i2c_get_clientdata(client);

-       disable_irq_wake(chip->gpio_int_n_irq);
+       device_init_wakeup(chip->dev, false);
        free_irq(chip->gpio_int_n_irq, chip);
        kthread_destroy_worker(chip->irq_worker);
        cancel_delayed_work_sync(&chip->bc_lvl_handler);
@@ -1809,6 +1811,11 @@ static int fusb302_pm_suspend(struct device *dev)

        /* Make sure any pending irq_work is finished before the bus suspends */
        kthread_flush_worker(chip->irq_worker);
+
+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               enable_irq_wake(chip->gpio_int_n_irq);
+       else
+               disable_irq(chip->gpio_int_n_irq);
        return 0;
 }

@@ -1819,6 +1826,11 @@ static int fusb302_pm_resume(struct device *dev)
        u8 pwr;
        int ret = 0;

+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               disable_irq_wake(chip->gpio_int_n_irq);
+       else
+               enable_irq(chip->gpio_int_n_irq);
+
        /*
         * When the power of fusb302 is lost or i2c read failed in PM S/R
         * process, we must reset the tcpm port first to ensure the devices
```

<!-- en PDF p.27; unit 172 -->

### 4.3 Type-C から Type-A への USB 3.1/DP DTS の構成 {#43-usb-31dp-dts-configuration-for-type-c-to-type-a}

<!-- en PDF p.27; unit 173 -->

Type-C の DTS 設定は Type-A USB 3.1/DP に arch/arm64/boot/dts/rockchip/RK3576-evb2.dtsi を参照して下さい。

<!-- en PDF p.27; unit 174 -->

```text
#USB2.0 PHY configuration for "phy-supply" attribute, used to control VBUS output at 5V
&u2phy0_otg {
        phy-supply = <&vcc5v0_otg>;
};

#VBUS GPIO configuration, controlled by this GPIO in the USB2.0 PHY driver
vcc5v0_otg: vcc5v0-otg {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_otg";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

#USB3.1/DP PHY0, configure DP to use lane2/3, the driver will automatically allocate lane0/1
for USB3.1 Rx/Tx
#If the hardware design uses DP on lane0/1, then "rockchip,dp-lane-mux = <0 1>" should be
configured here
#Note: Even if DP is not supported in the actual circuit, "rockchip,dp-lane-mux" must be
configured, otherwise the USBDP PHY driver cannot automatically allocate lanes to USB3.1
&usbdp_phy {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#Set "dr_mode" to "otg" and configure the "extcon" attribute to support software switching
between Device/Host mode
&usb_drd0_dwc3 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

<!-- en PDF p.27; unit 175 -->

### 4.4 Type-C to Type-A/Micro USB 2.0/DP DTS 設定 {#44-type-c-to-type-amicro-usb-20dp-dts-configuration}

<!-- en PDF p.27; unit 176 -->

Type-C の DTS 設定は、Type-A USB 2.0/DP の arch/arm64/boot/dts/rockchip/RK3576-test2.dtsi を参照して下さい。

<!-- en PDF p.27; unit 177 -->

```text
# USB2.0 PHY0 Configuration
# Configure the property "phy-supply" to control the VBUS output of 5V
# Configure the property "rockchip,sel-pipe-phystatus", indicating the selection of GRF to
control the pipe phystatus, replacing the control of USBDP PHY
# Configure the property "rockchip,dis-u2-susphy", where otg mode is an option, indicating
the function to close the USB2 PHY driver dynamically entering suspend mode is optional
&u2phy0_otg {
        vbus-supply = <&vcc5v0_otg>;
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

# VBUS GPIO Configuration, controlling this GPIO in the USB2.0 PHY driver
vcc5v0_otg: vcc5v0-otg {
        ...
};

# USB3.1/DP PHY, configure DP to use lanes 0/1/2/3
# According to the actual hardware design, configure the property "rockchip,dp-lane-mux"
# Configure the property maximum-speed = "high-speed", to notify the USBDP PHY driver to
restrict USB to USB2.0 only
&usbdp_phy {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy_dp {
        status = "okay";
};

&usbdp_phy_u3 {
        status = "okay";
};

# Configure the property "maximum-speed", to notify the DWC3 driver to restrict USB to
USB2.0 only
# Configure the property "snps,dis_u2_susphy_quirk", to disable the controller hardware's
suspend usb2 phy function, improving the stability of USB communication
# Configure the property "snps,usb2-lpm-disable", to disable the controller's Host mode LPM
function, improving the compatibility of USB peripherals
&usb_drd0_dwc3 {
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        extcon = <&u2phy0>;
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

<!-- en PDF p.29; unit 179 -->

### 4.5 Type-C USB 2.0 のみ DTS 構成 {#45-type-c-usb-20-only-dts-configuration}

<!-- en PDF p.29; unit 180 -->

構成 1. ハードウェア回路は、外部のType-Cコントローラチップを統合し、PDをサポート

<!-- en PDF p.29; unit 181 -->

```text
#USB2.0 PHY0 registers typec orientation switch, used for interaction with the TCPM
subsystem, to obtain USB hot-plug information
&u2phy0 {
        orientation-switch;
        status = "okay";

        port {
                u2phy0_orientation_switch: endpoint {
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG configuration
#Configuration property "rockchip,sel-pipe-phystatus", indicates the selection of GRF
control pipe phystatus, replacing the control of USBDP PHY
#Configuration property "rockchip,typec-vbus-det", indicates support for Type-C VBUS_DET
hardware designs that are always pulled high
#Configuration property "rockchip,dis-u2-susphy", optional, indicates disabling the USB2 PHY
driver's dynamic entry into suspend mode function
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Configure the USBDP CombPHY parent node
#Note: The usbdp_phy node must be correctly configured according to whether the actual
hardware circuit USBDP CombPHY is powered.
#Case 1. If the actual hardware circuit CombPHY is designed to be powered, then disable all
relevant parent nodes and child nodes of usbdp_phy, keeping the USBDP PHY in an
uninitialized state to achieve the lowest power consumption
&usbdp_phy {
        status = "disabled";
};
#Case 2. If the actual hardware circuit CombPHY is not powered, then enable the usbdp_phy
node and disable related child nodes to prevent system startup exceptions or USB download
function exceptions
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* To avoid power-off affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Limit u2 only, to avoid initializing USBDP PHY */
        status = "okay";
};

#Configure the USBDP CombPHY child nodes
&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

#Configure the DP controller
&dp {
        status = "disabled";
};

#Configure the USB3.1 OTG0 Controller
#Configure "phys = <&u2phy0_otg>", which means not to reference the USBDP PHY
#Configure maximum-speed = "high-speed", to inform the DWC3 driver to limit USB to USB2.0
only
#Configuration property "snps,dis_u2_susphy_quirk", to disable the controller's hardware
suspend usb2 phy function, improving the stability of USB communication
#Configuration property "snps,usb2-lpm-disable", to disable the controller's Host mode LPM
function, improving the compatibility of USB peripherals
&usb_drd0_dwc3 {
        dr_mode = "otg";
        status = "okay";
        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#Configure the external Type-C controller chip HUSB311
#Properties "I2C/interrupts/vbus-supply/usb_con" must be configured according to the actual
hardware design
#The property usbc0_orien_sw's remote-endpoint must be set to <&u2phy0_orientation_switch>
&i2c2 {
        status = "okay";
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                usbc0_role_sw: endpoint {
                        remote-endpoint = <&usb_drd0_role_switch>;
                };
        };

        usb_con: connector {
                compatible = "usb-c-connector";
                label = "USB-C";
                data-role = "dual";
                power-role = "dual";
                ......
                port {
                        usbc0_orien_sw: endpoint {
                                remote-endpoint = <&u2phy0_orientation_switch>;
                        };
                };
        };
};
```

<!-- en PDF p.31; unit 184 -->

構成 2. 外部タイプCコントローラチップのないハードウェア回路、デバイスのみType-C USB 2.0デバイスDTS構成をサポート

<!-- en PDF p.31; unit 185 -->

```text
#USB2.0 PHY0 OTG configuration
#Configuration property "rockchip,sel-pipe-phystatus", indicates the selection of GRF
control pipe phystatus, replacing the control of USBDP PHY
#Configuration property "rockchip,dis-u2-susphy", a required option, indicates disabling the
USB2 PHY driver's dynamic entry into suspend mode function
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Configure the USBDP CombPHY parent node
#Note: The usbdp_phy node must be correctly configured according to whether the actual
hardware circuit USBDP CombPHY is powered.
#Case 1. If the actual hardware circuit CombPHY is designed to be powered, then disable all
relevant parent nodes and child nodes of usbdp_phy, keeping the USBDP PHY in an
uninitialized state to achieve the lowest power consumption
&usbdp_phy {
        status = "disabled";
};
#Case 2. If the actual hardware circuit CombPHY is not powered, then enable the usbdp_phy
node and disable related child nodes to prevent system startup exceptions or USB download
function exceptions
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* To avoid power-off affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Limit u2 only, to avoid initializing USBDP PHY */
        status = "okay";
};
#Configure the USBDP CombPHY child nodes
&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

#Configure the DP controller
&dp {
        status = "disabled";
};

#Configure the USB3.1 OTG0 Controller
#Configure dr_mode = "peripheral", to inform the DWC3 driver to initialize in Device only
mode
#Configure "phys = <&u2phy0_otg>", which means not to reference the USBDP PHY
#Configure maximum-speed = "high-speed", to inform the DWC3 driver to limit USB to USB2.0
only
#Configuration property "snps,dis_u2_susphy_quirk", to disable the controller's hardware
suspend usb2 phy function, improving the stability of USB communication
&usb_drd0_dwc3 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        status = "okay";
};
```

<!-- en PDF p.32; unit 187 -->

構成3。 外部タイプCコントローラチップのないハードウェア回路、OTG対応(CC～IDレベル変換回路)

<!-- en PDF p.32; unit 188 -->

```text
#USB2.0 PHY0 OTG configuration
#Configuration property "rockchip,sel-pipe-phystatus", indicates the selection of GRF
control pipe phystatus, replacing the control of USBDP PHY
#Configuration property "rockchip,dis-u2-susphy", otg mode is an optional, indicates
disabling the USB2 PHY driver's dynamic entry into suspend mode function
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#Configure the USBDP CombPHY parent node
#Note: The usbdp_phy node must be correctly configured according to whether the actual
hardware circuit USBDP CombPHY is powered.
#Case 1. If the actual hardware circuit CombPHY is designed to be powered, then disable the
parent node and child nodes of usbdp_phy, keeping the USBDP PHY in an uninitialized state to
achieve the lowest power consumption
&usbdp_phy {
        status = "disabled";
};
#Case 2. If the actual hardware circuit CombPHY is not powered, then enable the usbdp_phy
node and disable related child nodes to prevent system startup exceptions or USB download
function exceptions
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* To avoid power-off affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Limit u2 only, to avoid initializing USBDP PHY */
        status = "okay";
};

#Configure the USBDP CombPHY child nodes
&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

#Configure the DP controller
&dp {
        status = "disabled";
};

#Configure the USB3.1 OTG0 Controller
#Configure dr_mode = "otg"
#Configure "phys = <&u2phy0_otg>", which means not to reference the USBDP PHY
#Configure maximum-speed = "high-speed", to inform the DWC3 driver to limit USB to USB2.0
only
#Configure "extcon" property, to support automatic switching between Device/Host mode
#Configuration property "snps,dis_u2_susphy_quirk", to disable the controller's hardware
suspend usb2 phy function, improving the stability of USB communication
#Configuration property "snps,usb2-lpm-disable", to disable the controller's Host mode LPM
function, improving the compatibility of USB peripherals
&usb_drd0_dwc3 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

<!-- en PDF p.34; unit 190 -->

### 4.6 USB 3.1 DTS の構成のためのタイプ A {#46-usb-31-dts-configuration-for-type-a}

<!-- en PDF p.34; unit 191 -->

USB3 OTG1 DTSの設定については、arch/arm64/boot/dts/rockchip/rk3576-evb1.dtsiを参照してください。

<!-- en PDF p.34; unit 192 -->

```text
#USB2.0 PHY1 configuration for "phy-supply" attribute to control VBUS output at 5V
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO configuration to control this GPIO in the USB2.0 PHY driver
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PC7 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#Enable USB3.1/SATA/PCIe Combo PHY
&combphy1_psu {
        status = "okay";
};

#Configure USB3.1 OTG1 Controller
&usb_drd1_dwc3 {
        dr_mode = "host";
        status = "okay";
};
```

<!-- en PDF p.34; unit 193 -->

### 4.7 DTS 電源なしで USB PHY のための構成 {#47-dts-configuration-for-usb-phy-without-power-supply}

<!-- en PDF p.34; unit 194 -->

USBDP PHY(OTG0 USB3.1およびDPの多重化)およびComboPHY1 (OTG1 USB3.1およびPCIe1/SATA1の多重化)のための外的な電源はシステムを操作力の使用量を減らし、ハードウェア回路の設計を簡素化するために無力であることができます。 ただし、システム起動例外やUSB機能異常を回避するために、ソフトウェアで対応するDTS設定を変更する必要があります。

<!-- en PDF p.35; unit 195 -->

#### 電源のない4.7.1 USBDP PHY DTS構成 {#471-usbdp-phy-dts-configuration-without-power-supply}

<!-- en PDF p.35; unit 196 -->

```text
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* Prevent power-off from affecting bus access and Logic
leakage to USBDP PHY */
        maximum-speed = "high-speed"; /* Restrict u2 only, to avoid initializing USBDP PHY
*/
        status = "okay";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};
```

<!-- en PDF p.35; unit 197 -->

カーネルの活発化のログ

<!-- en PDF p.35; unit 198 -->

```text
rockchip-usbdp-phy 2b010000.phy: Failed to enable usbdpphy because clamp is set
rockchip-usbdp-phy: probe of 2b010000.phy failed with error -95
```

<!-- en PDF p.35; unit 199 -->

さらに、書き込みツールは、USB3のダウンロード機能を無効にする必要があります。 それ以外の場合は、ファームウェアの故障をダウンロードマスクROMの問題があります。 変更方法は、次のようにします。 Windowsツールconfig.ini変更の場合:Linuxツールconfig.ini変更のためのUSB3_TRANSFER = FALSE:usb3_transfer_on =偽

<!-- en PDF p.35; unit 200 -->

#### 4.7.2 ComboPHY1 パワーレス DTS 構成 {#472-combophy1-powerless-dts-configuration}

<!-- en PDF p.35; unit 201 -->

ComboPHY1はOTG1のUSB 3.1に使用されますが、またSOCバスへのOTG1のUSB2のアクセスにも影響を与えます。 そのため、OTG1 USB2.0 が使用しているかに基づいて DTS の設定を行う必要があります。

<!-- en PDF p.35; unit 202 -->

1. OTG1 USB 3.1 は使用していませんが、USB 2.0 の機能は要求されます

<!-- en PDF p.35; unit 203 -->

```text
&combphy1_psu {
        rockchip,dis-u3otg1-port;
        status = "okay";
};

&usb_drd1_dwc3 {
        dr_mode = "host";
        phys = <&u2phy1_otg>, <&combphy1_psu PHY_TYPE_USB3>;  /* This must reference
combphy1_psu */
        phy-names = "usb2-phy", "usb3-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

<!-- en PDF p.36; unit 205 -->

2. OTG1 USB 2.0 と USB 3.1 は両方使用していません

<!-- en PDF p.36; unit 206 -->

```text
&combphy1_psu {
        status = "disabled";
};

&usb_drd1_dwc3 {
        status = "disabled";
};
```

<!-- en PDF p.36; unit 207 -->

### 4.8 Linux USB DT の設定に関する検討 {#48-considerations-for-configuring-linux-usb-dt}

<!-- en PDF p.36; unit 208 -->

#### 4.8.1 USB DTの重要な特性 {#481-important-properties-of-usb-dt}

<!-- en PDF p.36; unit 209 -->

##### 4.8.1.1 USB コントローラーの属性 {#4811-usb-controller-attributes}

<!-- en PDF p.36; unit 210 -->

1. 「usb-role-switch」は、PDコントローラーチップを搭載した標準の Type-C インターフェースにのみ使用されており、dr_mode 属性は「otg」として構成する必要があります。dr_mode が「otg」モードにない場合は、「usb-role-switch」の設定は行いません。

<!-- en PDF p.36; unit 211 -->

2. 「extcon」属性の主関数は、標準外型Cインタフェース(PDコントローラーチップ搭載)のハードウェア回路設計に適した、ODGモードを動的に切り替えることです。USBマイクロインターフェイスやType-Aインタフェースなどのスイッチング、およびコントローラがOTGモードで構成される仕組みで、OTGモードの動的切り替えを実現します。

<!-- en PDF p.36; unit 212 -->

3. 「snps、dis_u2_susphy_quirk」はUSBのコントローラーのハードウェアの自動中断機能をUSB 2.0で主に使用しましたりUSBコミュニケーションの安定性を高めるために解決だけに使用します;

<!-- en PDF p.36; unit 213 -->

4. 「snps、usb2-lpm-disable」は、主にUSB 2.0で使用しているホストモードでUSBコントローラーのLPM機能を無効化し、USB周辺機器の互換性を向上させるためのソリューションのみです。

<!-- en PDF p.36; unit 214 -->

##### 4.8.1.2 USB2 PHY属性 {#4812-usb2-phy-attributes}

<!-- en PDF p.36; unit 215 -->

1. 「vbus-supply」と「phy-supply」は、5V VBUS 出力を制御するために使用されるが、それらは異なる使用シナリオを持っています。 VBUS の動的切り替えをサポートする OTG ポートに "vbus-supply" が使用されます。 VBUS 5V がシステム電力を上回る直後に常に VBUS がいる USB HOST ポートに「phy- Supply」が使用されます。

<!-- en PDF p.36; unit 216 -->

2. 「ロックチップ、セルパイプフィスタ」、この属性は、GRF USB制御レジスタの設定、GRF制御管フィスタを選択してUSBDP PHYの制御を交換するために使用されます。 USB 2.0 で主に使用されて解決だけ。 USBDP PHYが有効になっていない場合、この属性は追加されなければなりません。そうしないと、USBデバイスは正常に動作できません。

<!-- en PDF p.36; unit 217 -->

3. Type-C VBUS_DETが常に高いのであるハードウェア設計を支えるのに「rockchip、typec-vbus-det」使用される;

<!-- en PDF p.36; unit 218 -->

4. 「ロックチップ、dis-u2-susphy」は、USB2 PHYドライバーの動的エントリをサスペンドモードに無効にします。主に<!--- en PDF p.37; 219 - > USB 2.0でのみソリューションを使用して、USB2 PHY出力クロックをUSBコントローラーに保存します。

<!-- en PDF p.37; unit 220 -->

##### 4.8.1.3 USBDPコンボPHYプロパティ {#4813-usbdp-combo-phy-properties}

<!-- en PDF p.37; unit 221 -->

1. 「ロックチップ、dp-lane-mux」は、非フル機能型Cソリューションで、DPマッピングのレーン番号を設定します。 DPは、例えば「ロックチップ、dp-lane-mux = &lt;2、3&gt;;」の2レーンまたは4レーンをサポートしています。」と、DP Lane0がUSBDP PHYのlane2にマッピングされ、DP Lane1はUSBDP PHYのlane3にマッピングされます。 同様に、「ロックチップ、dp-lane-mux = &lt;0、1、2、 3&gt;;「DP Lane0がUSBDP PHYのlane0にマップされていることを示します。 注:実際の回路では、USB3.1のみがサポートされていない場合、DPではなく「ロックチップ、dp-lane-mux」が構成されなければなりません。それ以外の場合は、USBDP PHYドライバはUSB3.1に自動的にレーンを割り当てることができません。

<!-- en PDF p.37; unit 222 -->

2. マックス・スピード = "高速"; このプロパティは、USBDP PHYドライバ内でのみ、USB2.0にUSBを制限し、このプロパティは、親ノードusbdp_phy内で構成されていることに注意します。

<!-- en PDF p.37; unit 223 -->

##### 4.8.1.4 USBC プロパティ {#4814-usbc-properties}

<!-- en PDF p.37; unit 224 -->

1. usbc ノードは、通常、i2c の子ノードとして機能し、互換性やreg などの基本的なプロパティに加えて、2 つの子ノードも含まれます。ポートとコネクタ。 ポートノードは、USBコントローラーと相互作用するロールスイッチプロパティを構成するために使用されます。 コネクタノードは、PDの基本プロパティの構成とは別に、altmodesとportsも含まれます(方向スイッチとaltmode muxの設定に使用されます) 2つの子ノード。

<!-- en PDF p.37; unit 225 -->

2. コネクターノードでは、シンク・プドおよびソース・プドのプロパティが、電圧/電流レベルやその他の電力能力を構成するために使われます。 RK3576 それぞれのシンクとソースとして機能するとき。 充電ICの能力に電圧/電流レベルが一致しなければならないことに注意することが重要です。 シンク・プドおよびソース・プドのフィールドは、PD Spec に準拠しなければならず、キーフィールドは、次のファイルで定義されたマクロを使用する必要があります。 include/dt-bindings/usb/pd.h

<!-- en PDF p.37; unit 226 -->

## 5. .. RK3576 USB OTGモード切替コマンド {#5-rk3576-usb-otg-mode-switching-commands}

<!-- en PDF p.37; unit 227 -->

RK3576 SDKは、USBメモリのOTG IDピンやType-Cインタフェースに依存するソフトウェアメソッドを介してホストまたは周辺モードに切り替えるためにUSB OTGを強制的にサポートします。 RK3576 Linux-6.1 カーネルを切り替える方法は2つあります。注記: メソッド1はUSB DTSの正しい設定に依存し、Type-Cインタフェースなしでハードウェア回路設計にのみ適用されます。 方法2には制限はありません。 そのため、ハードウェアとソフトウェアの正しい適応について不明な場合は、メソッド2をお勧めします。 方法1. [レガシー]

<!-- en PDF p.38; unit 228 -->

```text
#1.Force host mode
  echo host > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-
phy@0/otg_mode
```

<!-- en PDF p.38; unit 229 -->

方法2. [新規]

<!-- en PDF p.38; unit 230 -->

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/23000000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/23000000.usb/mode
```

<!-- en PDF p.38; unit 231 -->

## 6. .. タイプCコントローラーチップサポートリスト {#6-type-c-controller-chip-support-list}

<!-- en PDF p.38; unit 232 -->

テーブル17タイプCコントローラーチップサポートリスト

<!-- en PDF p.38; unit 233 -->

| タイプCのコントローラーの破片 モデル | Linux-6.1 の | 説明 |
| --- | --- | --- |
| ANX7411 | 試験で | ソフトウェアドライバは、さらなるテストを行うための機能をサポート |
| AW35615 | サポートされています | 優先的に使用するために、ResendPort Altモードとのよい両立性はハードウェアおよびソフトウェアFUSB302と十分に互換性があります |
| ET7301B | サポートされています | ハードウェアとソフトウェアFUSB302note1と完全に互換性があります |
| ET7303 | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはRT1711note2に非常に類似しました |
| FUSB302 | サポートされています | RKプラットフォームノート2で使用されている一般的なチップ |
| HUSB311 | サポートされています | RK3576 EVBのデフォルト破片はFUSB302と互換性があるハードウェアを使用しましたが、ソフトウェア ドライバーは互換性がない3 |
| RT1711H | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはET7303note4に非常に類似しました |
| WUSB3801 | サポートされていません | 単一線通信機構、高い誤差率は安定した通信を保証することができません。 |

<!-- en PDF p.38; unit 234 -->

注意1. Linux-6.1 は、TCPM ソフトウェアフレームワークと TCPCI プロトコルを採用しており、理論的に <!--- PDF p.39; ユニット 235 --> TCPCI 標準に基づいて設計されたすべての Type-C コントローラチップと互換性があります(例、ET7303/HUSB311/RT1711H)。注2。 小規模なパッケージ化ET7303(元の工場が現在大型パッケージを提供していないことが理解されています)は、RKプラットフォームを通じて検証されています。 カーネルは、CONFIG_TYPEC_ET7303を別々に有効化する必要があります。 詳細なDTS設定については、usbc0ノードのセクション Type-C USB 3.1/DP Full Function DTS Configuration を参照して下さい。ノード名、reg アドレス、および互換性のある属性のみが変更される必要があります。注3. FUSB302はHUSB311と直接取り替えることができます。 カーネルは、CONFIG_TYPEC_HUSB311を別々に使用し、DTS設定ポイントは上記のNote2と同じです。注4. RT1711HはFUSB302/ET7303と互換性があるハードウェアであり、ソフトウェア ドライバーはET7303に非常に類似しています。 カーネルは、CONFIG_TYPEC_RT1711Hを別々に有効化し、DTS設定ポイントは上記注記2と同じです。

<!-- en PDF p.39; unit 236 -->

## 7. . 参照文書 {#7-reference-documents}

<!-- en PDF p.39; unit 237 -->

1. 普遍的なシリアル バス タイプC ケーブルおよびコネクターの指定

<!-- en PDF p.39; unit 238 -->

2. 普遍的なシリアル バスの送達の指定

<!-- en PDF p.39; unit 239 -->

3. Rockchip開発者ガイドUSB EN

<!-- en PDF p.39; unit 240 -->

4. RockchipRK3576の技術の参照マニュアル

<!-- en PDF p.39; unit 241 -->

5. RK3576 EVB1/EVB2/TEST1/TEST2ハードウェア回路図

## ソースの違いと適応ノート {#source-differences-and-adaptation-notes}

ソース例はパスケース、ノード名、コメント、ページ分割で異なります。 appendix は、別の代替ソースコードブロックを保持します。 1 つの実行可能なスクリプトではなく、独立した例です。 電源データは、所定のベンダーテストのシナリオにのみ適用され、このサイトでは検証を行わない。

特に英語V1.2.0は、電源/非電力のUSBDPの親ノードケースとロックチップ、usbdpphy-clamp / 最大速度説明で§4.5タイプC USB2のみを拡張します。 完全なコードを保持します。中国以前の例は別々に追跡可能です。 両方のソースは、USB2 PHYs の 2 つだけ言及します。まだ PHY1/PHY2/PHY3 を §3.2.1: 未解決のソースの一貫性. 中国語の文体は標準PDタイプC方式を除外する一方、英語のextcon文は、PDコントローラーと非標準型Cをあいまいに言っています。 実際のマイクロ/タイプ-A 配線、dr_mode およびドライバーの実装を点検して下さい。 AW35615、phy/phy、およびアッパーケースのRK3576パスはソースのスペルのままです。

## 代替ソースコードの付録 {#alternate-source-original-code-appendix}

CN PDF p.18 · #159**

```text
usb2phy_grf: syscon@2602e000 {
        compatible = "rockchip,RK3576-usb2phy-grf", "syscon",
                     "simple-mfd";
        ......

        // USB2.0 PHY0
        u2phy0: usb2-phy@0 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy0_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };

        // USB2.0 PHY1
        u2phy1: usb2-phy@2000 {
                compatible = "rockchip,RK3576-usb2phy";
                ......
                u2phy1_otg: otg-port {
                        #phy-cells = <0>;
                        status = "disabled";
                };
        };
};

#USB3.1/DP Combo PHY
usbdp_phy: phy@2b010000 {
        compatible = "rockchip,rk3576-usbdp-phy";
        ......
        usbdp_phy_dp: dp-port {
                #phy-cells = <0>;
                status = "disabled";
        };
```

CN PDF p.19 · #160**

```text
        usbdp_phy_u3: u3-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};

#USB3.1/SATA/PCIe PHY1
combphy1_psu: phy@2b060000 {
        compatible = "rockchip,rk3576-naneng-combphy";
        ......
};
```

CN PDF p.19 · #163**

```text
#USB2.0 PHY配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
&u2phy0_otg {
        rockchip,typec-vbus-det;
};

#USB3.1/DP PHY，需要根据硬件设计，配置属性"sbu1-dc-gpios"和"sbu2-dc-gpios"
&usbdp_phy {
        orientation-switch;
        svid = <0xff01>;
        sbu1-dc-gpios = <&gpio2 RK_PA6 GPIO_ACTIVE_HIGH>;
        sbu2-dc-gpios = <&gpio2 RK_PA7 GPIO_ACTIVE_HIGH>;

        port {
                #address-cells = <1>;
                #size-cells = <0>;
                usbdp_phy_orientation_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_orien_sw>;
                };

                usbdp_phy_dp_altmode_mux: endpoint@1 {
                        reg = <1>;
                        remote-endpoint = <&dp_altmode_mux>;
                };
        };
};

#USB3.1 OTG0 Controller
&usb_drd0_dwc3 {
        dr_mode = "otg";
        usb-role-switch;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};
```

CN PDF p.20・#164**

```text
#VBUS GPIO配置，在Type-C控制器芯⽚驱动中控制该GPIO
vbus5v0_typec: vbus5v0-typec {
        compatible = "regulator-fixed";
        regulator-name = "vbus5v0_typec";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

#配置外置Type-C控制器芯⽚HUSB311
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
&i2c2 {
        status = "okay";

        usbc0: husb311@4e {
                compatible = "hynetek,husb311"; // 注意本 Note 1
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PA5 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                        usbc0_role_sw: endpoint {
                                remote-endpoint = <&usb_drd0_role_switch>;
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;

                        // 须根据实际的硬件设计进⾏配置充电/供电能⼒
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
```

CN PDF p.21・#165**

```text
                                        vdo = <0xffffffff>;
                                };
                        };

                        ports {
                                #address-cells = <1>;
                                #size-cells = <0>;

                                port@0 {
                                        reg = <0>;
                                        usbc0_orien_sw: endpoint {
                                                remote-endpoint =
<&usbdp_phy_orientation_switch>;
                                        };
                                };

                                port@1 {
                                        reg = <1>;
                                        dp_altmode_mux: endpoint {
                                                remote-endpoint =
<&usbdp_phy_dp_altmode_mux>;
                                        };
                                };
                        };
                };
        };
```

CN PDF p.21・#168**

```text
#配置外置Type-C控制器芯⽚HUSB311
&i2c2 {
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                ...... // 其它同HUSB311
        };
};
```

CN PDF p.21・#170**

```text
diff --git a/drivers/usb/typec/tcpm/fusb302.c b/drivers/usb/typec/tcpm/fusb302.c
index 77a050cd2e88..72bef94887b4 100644
--- a/drivers/usb/typec/tcpm/fusb302.c
+++ b/drivers/usb/typec/tcpm/fusb302.c
@@ -105,6 +105,7 @@ struct fusb302_chip {
        bool vbus_on;
        bool charge_on;
        bool vbus_present;
+       bool wakeup;
        enum typec_cc_polarity cc_polarity;
        enum typec_cc_status cc1;
        enum typec_cc_status cc2;
```

CN PDF p.22・#171**

```text
@@ -1769,7 +1770,8 @@ static int fusb302_probe(struct i2c_client *client,
                dev_err(dev, "cannot request IRQ for GPIO Int_N, ret=%d", ret);
                goto tcpm_unregister_port;
        }
-       enable_irq_wake(chip->gpio_int_n_irq);
+       chip->wakeup = device_property_read_bool(dev, "wakeup-source");
+       device_init_wakeup(dev, true);
        i2c_set_clientdata(client, chip);

        return ret;
@@ -1788,7 +1790,7 @@ static void fusb302_remove(struct i2c_client *client)
 {
        struct fusb302_chip *chip = i2c_get_clientdata(client);

-       disable_irq_wake(chip->gpio_int_n_irq);
+       device_init_wakeup(chip->dev, false);
        free_irq(chip->gpio_int_n_irq, chip);
        kthread_destroy_worker(chip->irq_worker);
        cancel_delayed_work_sync(&chip->bc_lvl_handler);
@@ -1809,6 +1811,11 @@ static int fusb302_pm_suspend(struct device *dev)

        /* Make sure any pending irq_work is finished before the bus suspends */
        kthread_flush_worker(chip->irq_worker);
+
+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               enable_irq_wake(chip->gpio_int_n_irq);
+       else
+               disable_irq(chip->gpio_int_n_irq);
        return 0;
 }

@@ -1819,6 +1826,11 @@ static int fusb302_pm_resume(struct device *dev)
        u8 pwr;
        int ret = 0;

+       if (device_may_wakeup(dev) && (!chip->vbus_on || chip->wakeup))
+               disable_irq_wake(chip->gpio_int_n_irq);
+       else
+               enable_irq(chip->gpio_int_n_irq);
+
        /*
         * When the power of fusb302 is lost or i2c read failed in PM S/R
         * process, we must reset the tcpm port first to ensure the devices
```

CN PDF p.22・#174**

```text
#USB2.0 PHY配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy0_otg {
        phy-supply = <&vcc5v0_otg>;
};
```

CN PDF p.23 · #175**

```text
#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_otg: vcc5v0-otg {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_otg";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PD1 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&usb_otg0_pwren>;
};

#USB3.1/DP PHY0，只需配置DP使⽤lane2/3,驱动会⾃动分配lane0/1给USB3.1 Rx/Tx
#如果硬件设计DP使⽤lane0/1，则此处应配置"rockchip,dp-lane-mux = <0 1>"
#注意：实际电路中，即使未⽀持DP，也需要配置"rockchip,dp-lane-mux"，否则USBDP PHY驱动⽆法⾃
动分配lane给USB3.1
&usbdp_phy {
        rockchip,dp-lane-mux = <2 3>;
};

#USB3.1 OTG0 Controller
#配置"dr_mode"为"otg"，同时配置"extcon"属性，才能⽀持软件切换Device/Host mode
&usb_drd0_dwc3 {
        dr_mode = "otg";
        extcon = <&u2phy0>;
        status = "okay";
};
```

CN PDF p.23 ・・・ #178**

```text
#USB2.0 PHY0配置
#配置属性"phy-supply"，⽤于控制VBUS输出5V
#配置属性"rockchip,sel-pipe-phystatus"，表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，otg mode为可选项，表⽰关闭USB2 PHY驱动动态进⼊suspend
mode的功能
&u2phy0_otg {
        vbus-supply = <&vcc5v0_otg>;
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_otg: vcc5v0-otg {
        ...
};
```

CN PDF p.24・#179**

```text
#USB3.1/DP PHY，配置DP使⽤lane0/1/2/3
#需要根据实际的硬件设计，配置属性"rockchip,dp-lane-mux"
#配置属性maximum-speed = "high-speed"，通知USBDP PHY驱动将USB限制为USB2.0 only
&usbdp_phy {
        maximum-speed = "high-speed";
        rockchip,dp-lane-mux = < 0 1 2 3 >;
        status = "okay";
};

&usbdp_phy_dp {
        status = "okay";
};

&usbdp_phy_u3 {
        status = "okay";
};

#配置属性"maximum-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
#配置属性"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usb_drd0_dwc3 {
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        extcon = <&u2phy0>;
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

CN PDF p.24・#182**

```text
#USB2.0 PHY0注册typec orientation switch，⽤于与TCPM⼦系统交互，获取USB热拔插的信息
&u2phy0 {
        orientation-switch;
        status = "okay";

        port {
                u2phy0_orientation_switch: endpoint {
                        remote-endpoint = <&usbc0_orien_sw>;
                };
        };
};

#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus",表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,typec-vbus-det"，表⽰⽀持Type-C VBUS_DET常拉⾼的硬件设计
#配置属性"rockchip,dis-u2-susphy"，可选项，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
```

CN PDF 4.11 リリース

```text
        rockchip,sel-pipe-phystatus;
        rockchip,typec-vbus-det;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY0的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};

&dp {
        status = "disabled";
};

#配置USB3.1 OTG0 Controller
#配置"phys = <&u2phy0_otg>",即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
#配置属性"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usb_drd0_dwc3 {
        dr_mode = "otg";
        status = "okay";
        maximum-speed = "high-speed";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        usb-role-switch;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        port {
                usb_drd0_role_switch: endpoint {
                        remote-endpoint = <&usbc0_role_sw>;
                };
        };
};

#配置外置Type-C控制器芯⽚HUSB311
#需要根据实际的硬件设计，配置"I2C/interrupts/vbus-supply/usb_con"的属性
#需要配置usbc0_orien_sw的属性remote-endpoint = <&u2phy0_orientation_switch>
&i2c2 {
        status = "okay";
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                interrupt-parent = <&gpio0>;
                interrupts = <RK_PC4 IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
```

CN PDF p.26 · #184**

```text
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus5v0_typec>;
                status = "okay";

                port {
                        usbc0_role_sw: endpoint {
                                remote-endpoint = <&usb_drd0_role_switch>;
                        };
                };

                usb_con: connector {
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        ......
                        port {
                                usbc0_orien_sw: endpoint {
                                        remote-endpoint =
<&u2phy0_orientation_switch>;
                                };
                        };
                };
        };
```

CN PDF p.26 · #186**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus",表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，必选项，表⽰关闭USB2 PHY驱动动态进⼊suspend mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "peripheral"，通知DWC3驱动初始化为Device only mode
#配置"phys = <&u2phy0_otg>",即不引⽤USBDP PHY
```

CN PDF p.27 · #187**

```text
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
&usb_drd0_dwc3 {
        dr_mode = "peripheral";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        status = "okay";
};
```

CN PDF p.27 · #189**

```text
#USB2.0 PHY0 OTG配置
#配置属性"rockchip,sel-pipe-phystatus",表⽰选择GRF控制pipe phystatus，替代USBDP PHY的
控制
#配置属性"rockchip,dis-u2-susphy"，otg mode为可选项，表⽰关闭USB2 PHY驱动动态进⼊suspend
mode的功能
&u2phy0_otg {
        rockchip,sel-pipe-phystatus;
        rockchip,dis-u2-susphy;
        status = "okay";
};

#disable USBDP PHY的所有相关节点，让USBDP PHY0处于未初始化状态，达到最低功耗的⽬的
&usbdp_phy {
        status = "disabled";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
}

#配置USB3.1 OTG0 Controller
#配置dr_mode = "otg"
#配置"phys = <&u2phy0_otg>",即不引⽤USBDP PHY
#配置maximum-speed = "high-speed"，通知DWC3驱动将USB限制为USB2.0 only
#配置"extcon"属性，才能⽀持⾃动切换Device/Host mode
#配置属性"snps,dis_u2_susphy_quirk"，关闭控制器硬件suspend usb2 phy的功能，提⾼USB通信的
稳定性
#配置属性"snps,usb2-lpm-disable"，关闭控制器Host mode的LPM功能，提⾼USB外设的兼容性
&usb_drd0_dwc3 {
        dr_mode = "otg";
        phys = <&u2phy0_otg>;
        phy-names = "usb2-phy";
        maximum-speed = "high-speed";
        extcon = <&u2phy0>;
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
```

CN PDF p.28・#190**

```text
};
```

CN PDF p.28・#193**

```text
#USB2.0 PHY1配置"phy-supply"属性，⽤于控制VBUS输出5V
&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
}

#VBUS GPIO配置，在USB2.0 PHY驱动中控制该GPIO
vcc5v0_host: vcc5v0-host {
        compatible = "regulator-fixed";
        regulator-name = "vcc5v0_host";
        regulator-boot-on;
        regulator-always-on;
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
        gpio = <&gpio0 RK_PC7 GPIO_ACTIVE_HIGH>;
        vin-supply = <&vcc5v0_device>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
};

#使能USB3.1/SATA/PCIe Combo PHY
&combphy1_psu {
        status = "okay";
};

#配置USB3.1 OTG1 Controller
&usb_drd1_dwc3 {
        dr_mode = "host";
        status = "okay";
};
```

CN PDF p.29 ・・・ #197**

```text
&usbdp_phy {
        rockchip,usbdpphy-clamp; /* 避免断电影响到总线访问和Logic漏电到USBDP PHY */
        maximum-speed = "high-speed"; /* 限制 u2 only，避免初始化 USBDP PHY */
        status = "okay";
};

&usbdp_phy_dp {
        status = "disabled";
};

&usbdp_phy_u3 {
        status = "disabled";
};
```

CN PDF p.29 ・・・ 204**

```text
&combphy1_psu {
        rockchip,dis-u3otg1-port;
        status = "okay";
};

&usb_drd1_dwc3 {
        dr_mode = "host";
        phys = <&u2phy1_otg>, <&combphy1_psu PHY_TYPE_USB3>;  /* 这⾥必须要引⽤
combphy1_psu */
        phy-names = "usb2-phy", "usb3-phy";
        maximum-speed = "high-speed";
        snps,dis_u2_susphy_quirk;
        snps,usb2-lpm-disable;
        status = "okay";
};
```

CN PDF p.31・#228**

```text
#1.Force host mode
  echo host > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-
phy@0/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/2602e000.syscon/2602e000.syscon:usb2-
phy@0/otg_mode
```

{% endraw %}


<!-- rk3576-hardware-v11-deep-20261109 -->

## RK3576 USBおよびタイプCハードウェア補足:多重化、回復および保護 {#rk3576-usb-and-type-c-hardware-supplement-multiplexing-recovery-and-protection}

既存のUSBとDTSガイドを事前保守しながら、ハードウェア設計ガイドV1.1から回路制約を追加します。 コントローラーのカウントは、同時に使用可能な製品ポートの数ではありません。 PHY のマルチプレックス、ホスト/デバイスの役割、電源を最初に解決します。

SoC ボード設計については、中国語および英語の RK3576 ハードウェア設計ガイド V1.1 (2024-05-28) に基づいています。 CM5 キャリアはモジュール インターフェイスに従う必要があります。 Sige5 はソフトウェア/周辺機器のベースラインを確立できます。このガイドは、すべての製品に対して 1 つの SDK/BSP またはカーネルを規定するものではありません。各基板を確認します。値はソース参照値であり、ArmSoM の測定値ではありません。

**RK3576_Hardware_Design_Guide_V1.1_20240528_EN.pdf** · §2.3.4

## 複数倍の境界 {#multiplexing-boundaries}

OTG0 USB3は、コンボPHYをDPと共有します。 USB2は別のPHYを持っていますが、同じコントローラーのUSB2およびUSB3はホスト/デバイスの役割を反対することができません。 OTG1 ComboPHY1はPCIe1/SATA1を共有します。 PCIe/SATA を選択するガイドは、USB2 OTG1 も無効にしています。低速部分は独立していません。

## 右側のレーンと検出ピンを準備します {#reserve-the-right-lanes-and-detection-pins}

ホスト専用の製品でも、ダウンロード/デバッグ用のUSB2_OTG0_DP/DMおよびVBUSDETを保存する必要があります。 USB3ファームウェアのダウンロードは、SSRX1 / SSTX1を使用しています。 同時2レーンDPはスワップオンを必要とします。 タイプCのオリエンテーション、PD制御およびDPの配分はコネクターの出現だけに実質回路およびBSPと、ちょうど一致しなければなりません。

## VBUSDETおよび保護 {#vbusdet-and-protection}

VBUSDETは40kΩの内部プルダウンを持っています。 デバイスモードの高レベルは2.7-3.3V、通常3Vです。 2.3V上の検出のしきい値がピン5Vの許容をしません。 ガイドは100nFのろ過を使用します;タイプC 4.7kΩは3.3Vに引き込みます特定の参照の関係です。 USB2 ESDのキャパシタンスは≤3pFおよびSS ≤0.3pFです。 SS TXは100nF ACカップリングおよびRXの参照0Ωリンクを使用します。 ホスト5Vは、現在の制限とフィルタリングを必要とします。 HDDバルクキャパシタンスも、突出評価が必要です。

## 設計パラメータとレビューテーブル {#design-parameters-and-review-table}

| アイテム | 価値または純 | レビューノート |
| --- | --- | --- |
| USB2シリーズ抵抗器 | 2.2Ω | 参照回路ごとのDP/DM |
| IDの保護 | 100Ω + ESD | USB 1.8V への 12kΩ 内部のプルアップについて |
| SS TXカップリング | スタンダード | 0201 推奨; コネクタの近くの保護 |
| ホストフィルタリング | 22μF + 100nF | HDDの参照≥100μF;inrushを評価して下さい |

## 参照回路および図 {#reference-circuits-and-figures}

以下の参照ページには、関連する回路またはタイミング図が含まれています。クリックするとフル解像度になります。指定子とコンポーネントの値は、ArmSoM 製品回路図ではなく、リファレンス デザインに属します。

[![RK3576の設計ガイドの参照・ 2-71/ 2-72](/assets/rk3576-hardware-series/rk3576-en-p90.webp)](/assets/rk3576-hardware-series/rk3576-en-p90.webp)

オリジナル・PDF 90・2-71・2-72

## ArmSoM製品開発パス {#armsom-products-and-development-path}

CM5は、カスタムキャリアに統合コンピューティングをもたらします。 Sige5は、初期のLinuxと周辺評価をサポートしています。 SoCインターフェース機能では製品が露出するわけではありません。 購入やレイアウト前にコネクタ、ボードリビジョン、システムイメージをチェックします。

- [ArmSoM CM5](https://www.armsom.org/cm5)・[CM5 Docs](https://docs.armsom.org/armsom-cm5)
- [ArmSoM Sige5](https://www.armsom.org/sige5)・[Sige5 Docs](https://docs.armsom.org/armsom-sige5)

## シリーズ読書注文 {#series-reading-order}

- [RK3576 ハードウェア設計シリーズ:最小システムから DDR および USB](/ja/articles/rk3576-hardware-design-series/)
- [RK3576 最小システム: 回路図のレビューから再現可能な最初のブートまで](/ja/articles/rk3576-hardware-bringup/)
- [RK3576時計設計:24MHzクリスタル、32kHzスタンバイと周辺クロック](/ja/articles/rk3576-clock-circuit-design/)
- [RK3576 リセット設計: NPOR、RK806S-5、ウォッチドッグおよびサーマルシャットダウン](/ja/articles/rk3576-reset-watchdog-design/)
- [RK3576 ブートおよびデバッグの設計: ストラップ、Maskrom、UART および JTAG](/ja/articles/rk3576-boot-debug-design/)
- [RK3576 レールとデカップリング: CPU、GPU、NPU、および LOGIC の供給計画](/ja/articles/rk3576-power-domain-design/)
- [RK3576およびRK806S-5: PMICの選択、制御ピンおよびフィードバック](/ja/articles/rk3576-rk806s5-pmic-design/)
- [RK3576 電源シーケンスとスタンバイ: リセット、保持レールおよびウェイク パス](/ja/articles/rk3576-power-sequencing-standby/)
- [RK3576 DDR 回路と電源: LPDDR4、LPDDR4X、および LPDDR5](/ja/articles/rk3576-ddr-circuit-power/)
- [RK3576 DDR PCB 配線: インピーダンス、長さ、リターン パス、および PDN](/ja/articles/rk3576-ddr-pcb-routing/)
