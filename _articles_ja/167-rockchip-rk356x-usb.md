---
title: 'RK356x USB 開発者ガイド: コントローラー、PHYs、インターフェイス回路および DTS'
description: 'RK356x USB 開発者ガイド: コントローラー、PHYs、インターフェイス回路および DTS — V1.4.0'
translation_key: 167-rockchip-rk356x-usb
slug: 167-rockchip-rk356x-usb
lang: ja
date: '2026-10-24'
author: ArmSoM 編集部 · Rockchip 資料に基づく
category: interfaces
reference_products:
- Sige3
- CM3
- AIM3
- KVM
products: []
tags:
- ArmSoM
- Rockchip
- USB
- タイプC
- PHY
- DTS
excerpt: 'RK356x USB 開発者ガイド: コントローラー、PHYs、インターフェイス回路および DTS — V1.4.0'
last_modified_at: '2026-12-01'
translation_status: draft
translation_method: machine-assisted; editorial review pending
---

{% raw %}

Rockchip RK356x USB V1.4.0、中国語、英語の版からの完全な技術的な内容。 スコープ: RK356x、Linux 4.19+。 これは、すべてのボード上のサポートの主張ではなく、ArmSoMプラットフォームリファレンスです。 基板、SDK/BSP、カーネルブランチ、USB/DPピン、VBUS 供給、Type-C コントローラーを確認します。 いいえArmSoMハードウェア検証が行われました。結果と出力はソース例です。 中国語は中国オリジナルの図を使用しています。英語、ロシア語、ドイツ語は英語のオリジナル図を使用します。

ソース概要:RK356x USBコントローラーとUSB PHYのハードウェアとソフトウェアドライバの設計を理解し、柔軟な製品固有のUSB設計と迅速な開発を実現します。 オリジナルスコープ表:RK3566とRK3568、Linux-4.19以降。

> サポートとデバッグのステータスは、現在のSDKではなく、ソースドキュメント期間を記述します。 パワーと配線は、コンポーネントの評価に準拠しなければなりません。 コマンドは、レビューと適応されたテストデバイスが必要です。ここで実行されたものはどれもありませんでした。

[ArmSoM Docs](https://docs.armsom.org/)・[RockchipLinux](https://github.com/rockchip-linux)

## 1. . RK356x USBのコントローラーおよびPHYの紹介 {#1-rk356x-usb-controller-and-phy-introduction}

RK356x USB コントローラーのサポートリストは、以下の表1に示されています。 表1 RK356x USBのコントローラーのリスト

| チップ/コントローラー | USB 2.0 のポスト(EHCI/OHCI) | USB 3.0/2.0 OTG (DWC3/xHCI) |
| --- | --- | --- |
| RK3566 | 2 | 2 (OTG 2.0 + ホスト3.0) |
| RK3568 | 2 | 2 (OTG 3.0 + ホスト3.0) |

RK356x USB PHY サポートリストは、以下の表2に示されています。 表2 RK356x USB PHYのリスト

| チップ/PHY | USB 2.0 のコンボフィー | USB 3.0/SATA/QSGMIIのコンボファイ |
| --- | --- | --- |
| RK3566 | 2 [2×ポート] | 1 |
| RK3568 | 2 [2×ポート] | 2 |

注:

1. 表では、N は N 独立した USB のコントローラーのためのサポートを示します;

2. 表では、 [2×ポート] は、PHY が 2 つの USB ポートをサポートしていることを示します。

3. 表では、USB コントローラーが EHCI コントローラーと OHCI コントローラーを統合していることを示します。 「DWC3/xHCI」 は USB コントローラーが DWC3 コントローラーと xHCI コントローラーを統合したことを示しています。

4. RK3566のDWC3 OTGのコントローラーはOTG 2.0だけを支え、OTG 3.0を支えません、従ってそれはUSB 2.0 480Mbpsの移動だけを支えることができます;RK3566およびRK3568のUSBモジュール間の相違はRK3568がOTG 3.0を支えるRK3566はOMG 2.0を、ZQZだけ支えます しかし、両方のサポート1 USB 3.0ホストと2 USB 2.0ホスト。 図1-1に示すように、RK3568 USB コントローラーと PHY の接続図です。 図1-1から、次の点を見ることができる:

1. USB 3.0 OTG コントローラーは SATA_0 のコントローラーと USB3/SATA のコンボ PHY_0 を使用して多重化されます;

2. USB 3.0 Host_1 のコントローラーは SATA_1/QSGMII のコントローラーと USB3/SATA/QSGMII のコンボ PHY_1 と多重化されます;

3. USB 3.0 OTG コントローラーおよび USB 3.0 Host_1 のコントローラーはそれぞれ USB 2.0 の櫛 PHY_0 の port0 および port1 を使用します;

4. USB 2.0 Host_2 コントローラーと USB 2.0 Host_3 コントローラーは、それぞれ USB 2.0 のコンブ PHY_1 の port0 および port1 を使用します。

USB3/SATAコンボPHY_0およびUSB3/SATA/QSGMIIコンボPHY_1は、同時に1つの作業モードをサポートできるだけでなく、USB3とSATAのQSGMIIインターフェイスは相互に排他的であるという点に注意する必要があります。 開発者は、対応する周辺インターフェースを有効にするために、製品フォームに応じてカーネルDTSを柔軟に設定できます。 USB DTSの設定方法は、RK356x USB DTS設定を参照してください。

![オリジナルテクニカルフィギュア1、英語PDFページ6](/docs/rockchip-rk356x-usb/assets/en-p006-figure-01.webp)

※オリジナルテクニカルフィギュア1、英語PDF6*

図1-1 RK3568 USB コントローラーと PHYs の接続図

## 2. . RK356x USBハードウェア回路設計 {#2-rk356x-usb-hardware-circuit-design}

このセクションでは、RK356x USB が実用的なアプリケーションでサポートできるさまざまなハードウェア回路設計スキームを主に示しています。 下の図2-1に示すように、RK3568 USBインターフェイス図は、RK3568 USBは、1 USB 3.0 OTGインタフェース、1 USB 3.0ホストインターフェース、1 USB 3.0ホストインターフェース、2 USB 2.0ホストインターフェースを含む4つのUSB周辺インターフェースの合計をサポートすることを示しています。 同様に、RK3566 USBはまた1 USB 2.0 OTGインターフェイス、1 USB 3.0ホスト インターフェイス、1 USB 2.0のホスト インターフェイスおよび2 USB 2.0のホスト インターフェイスを含む4つのUSBの周辺インタフェースを、支えます。

![オリジナルテクニカルフィギュア2、英語PDFページ7](/docs/rockchip-rk356x-usb/assets/en-p007-figure-01.webp)

※オリジナルテクニカルフィギュア2、英語PDFページ7*

図2-1 RK3568 USB周辺インターフェースの回路図

### 2.1 RK356x USB 2.0/3.0電源およびパワー消費量 {#21-rk356x-usb-2030-power-supply-and-power-consumption}

コントロール

電力消費制御の原則は次のとおりです。

1. ハードウェア回路設計では、USB 2.0 PHYまたはコンボPHYの電源を直接切断することが可能な場合は、PHY電力消費量は0で、対応するDTSノード構成は無効に設定する必要があります。

2. ハードウェア回路設計では、USB 2.0 PHYの電源を確保する必要がある場合は、DTSで、PHYに対応するポートノードの両方が有効に設定されているため、PHYドライバは未使用ポートを中断モードに入るように設定する必要があります。

3. 未使用の USB コントローラーでは、対応するコントローラー DTS ノードは無効に設定する必要があります。

4. 未使用のコンボ PHY の場合、対応するコンボ PHY DTS ノードは無効に設定する必要があります。

#### 2.1.1 RK356x USB 2.0/3.0のコントローラーの電源およびパワー消費量制御 {#211-rk356x-usb-2030-controller-power-supply-and-power-consumption-control}

RK356x USB 2.0/3.0 コントローラーの電源は VDD_LOGIC であり、USB 3.0 のコントローラーは PCIE/SATA/XPCS が付いている内部電力ドメイン PD_PIPE を共有します、それは動的に USB 3.0 コントローラーのパワー消費量を減らすために USB 3.0 インターフェイスの作動状態に基づいて PD_PIPE のスイッチを制御することができます。 ただし、USB 2.0 コントローラーは電源ドメインがない場合 RK356x Linuxカーネルは、USB 3.0 OTGのPD_PIPEの動的スイッチをサポートしており、USBホストの自動サスペンション機能(USBホストコントローラーに自動入る)をサポートしていると指摘されているので、外部デバイスがUSBホストインターフェイスに接続されていないときに、低電力状態を中断するのを防ぎます。そのため、開発者はUSB 2.0/3.0コントローラの消費電力制御をデバッグする必要はありません。 製品にすべてのUSBインターフェイスが不要の場合、未使用のUSBコントローラーのDTSを構成して、USBコントローラーの消費電力を削減することをお勧めします。 以下は、USB 2.0 Host_2とUSB 2.0 Host_3を無効にする方法です。

```text
&usb_host0_ehci {
        status = "disabled";
};

&usb_host0_ohci {
        status = "disabled";
};
&usb_host1_ehci {
        status = "disabled";
};

&usb_host1_ohci {
        status = "disabled";
};
```

#### 2.1.2 RK356x USB 2.0 PHYsの電源およびパワー消費量制御 {#212-rk356x-usb-20-phys-power-supply-and-power-consumption-control}

RK356xは2 USB 2.0コンボPHYsを含んでいます。 具体的には、USB OTGとUSB Host_1はUSB 2.0コンボPHY_0を利用しています。 USB Host_2とUSB Host_3はUSB 2.0コンボPHY_1を使用します。 各 USB 2.0 のコンボ PHY は 3 つの電圧柵によって動力を与えられる: 3.3V、1.8V、および 0.9V は、表 3 で示しました。 実際の回路では、指定された最小値よりも電圧値が、または指定された最小値(±10%の電圧許容差)を下回る場合は、異常なUSB接続につながる可能性があることに注意することが重要です。 表3 USB 2.0 PHYの電源

| 供給電圧 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- |
| USB_AVDD_3V3 | 3.0 | 3.3 | 3.6 | V |
| USB_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| USB_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |

![オリジナルテクニカルフィギュア3、英語PDFページ8](/docs/rockchip-rk356x-usb/assets/en-p008-figure-01.webp)

※オリジナルテクニカルフィギュア3、英語PDFページ8*

図2-2 USB 2.0 コンボPHY_0(OTGとHost_1用)電源回路

![オリジナルテクニカルフィギュア4、英語PDFページ9](/docs/rockchip-rk356x-usb/assets/en-p009-figure-01.webp)

※オリジナルテクニカルフィギュア4、英語PDFページ9*

図2-3 USB 2.0コンボPHY_1(Host_2およびHost_3用)電源回路 電源回路 電源回路の後、USB 2.0コンボPHYは、デフォルトで正常に動作するように構成され、USB PHYドライバ内の動的電力消費制御が必要である(PHYドライバコードによってサポート)、またはUSB PHYへの電源が切断されるべきである。 USB 2.0コンボPHY_0はUSB OTGに使用され、USBファームウェアが最小限でダウンロードできるように注意する必要があります。そのため、USB 2.0コンボPHY_0への電源を中断しないでください。 実際のRK356x製品では、USB 2.0 PHYの消費電力最適化のための一般的なシナリオは次のとおりです。この製品はUSB OTG機能をサポートし、USB 3.0 Host_1 / USB 2.0 Host_2 / USB 2.0 Host_3を必要としません。 USB 2.0 PHY の消費電力を以下のように最適化することをお勧めします。

1. カーネルDTSのu2phy0_hostノードを無効にします。目的は、PHYドライバのプローブプロセス中にu2phy0_hostの初期化を防ぐことです。これにより、u2phy0_hostの消費電力が増加します。

2. ハードウェア回路図2-4で示されているUSB 2.0コンボPHY_1の電源を取り外し、コンボPHY_1の3つのパワーレールを地面に置きます。

![オリジナルテクニカルフィギュア5、英語PDFページ10](/docs/rockchip-rk356x-usb/assets/en-p010-figure-01.webp)

※オリジナルテクニカルフィギュア5、英語PDF10*

図2-4 USB 2.0コンボPHY_1(Host_2およびHost_3用)の電源回路を切断するCombo PHY_1はUSB 2.0ホスト2とUSB 2.0ホスト3に対応しているため、PHYノードu2phy1_hostとu2phy1_otgを無効にするために、カーネルDTSを変更する必要があります。 カーネルDTSの対応するUSBコントローラーノードusb_host1_ehciとusb_host1_ohciも、以下に示すようにします。

```text
&usb_host1_ehci {
    status = "disabled";
};

&usb_host1_ohci {
    status = "disabled";
};

&u2phy1_host {
    status = "disabled";
};

&u2phy1_otg {
    status = "disabled";
};
```

USB PHYが電源が入っていないと、カーネルDTSの対応するUSBコントローラーノードが無効にされていない場合、カーネル初期化はUSBコントローラーの初期化でハングします。 典型的なログは次の通りです。

```text
[    1.240101] ohci_hcd: USB 1.1 'Open' Host Controller (OHCI) Driver
[    1.241896] ohci-platform: OHCI generic platform driver
[    1.242698] ohci-platform fd8c0000.usb: Generic Platform OHCI controller
[    1.243686] ohci-platform fd8c0000.usb: new USB bus registered, assigned bus number 3
```

#### 2.1.3 RK356x USB 3.0 PHYsの電源およびパワー消費量制御 {#213-rk356x-usb-30-phys-power-supply-and-power-consumption-control}

RK3566 USB 3.0 Host_1は、回路図のUSB3 / SATA / QSGMIIコンボPHY_1(MULTI_PHY1への応答)を利用しています。 RK3568 USB 3.0 OTG は、USB3/SATA のコンボ PHY_0 (回路図の MULTI_PHY0 に相当する) を使用します。 USB 3.0 Host_1は、USB3 / SATA / QSGMIIコンボPHY_1(回路図のMULTI_PHY1に相当する対応)。 RK356x MULTI_PHY0 / MULTI_PHY1 / MULTI_PHY2は、図2-5で示すように、同じ電源を使用します。 電源2本付:0.9V、1.8V これらの2つの電源の電圧要件については、表4を参照してください。 表4 USB 3.0のコンボPHYの電源

| 供給電圧 | 分 | タイプ | マックス | ユニット |
| --- | --- | --- | --- | --- |
| MULTI_PHY_AVDD_1V8 | 1.62 | 1.8 | 1.98 | V |
| MULTI_PHY_AVDD_0V9 | 0.81 | 0.9 | 0.99 | V |

![オリジナルテクニカルフィギュア6、英語PDFページ11](/docs/rockchip-rk356x-usb/assets/en-p011-figure-01.webp)

※オリジナルテクニカルフィギュア6、英語PDFページ11*

図2-5 RK356x多PHYsのパワー回路 チップが動力を与えられた場合、3つのMULTI_PHY0/MULTI_PHY1/MULTI_PHY2はデフォルトによって働く状態にあります。 UBootでは、PHY はソフトウェア設定でリセット状態に設定され、消費電力が最も低い PHY を維持します。 カーネルを入力すると、USB 3.0/SATA/PCIE/QSGMII コントローラードライバーが、PSH のリセットを解放する rockchip_combphy_init() 関数を呼び出す。 Combo PHY が USB 3.0 モードで動作する場合、PHY の PIPE 状態 (P0/P1/P2/P3) は、USB 3.0 コントローラーのハードウェアによって自動的に制御され、異なる作業シナリオに従って P0/P1/P2/P3 状態を動的に入退出します。 例えば、USB 3.0ホストにUSBデバイスが入らないと、PIPEはP3状態にあります。U3ディスクが差し込まれると、P0状態に切り替えます。USB 3.0 HUBが接続されると、HUBの下り線が他のUSB周辺に接続されていない限り、PIPE状態が自動的にP3状態に入ります。 USB周辺機器がUSB3 HUBに差し込まれた場合、PIPE状態はP0に切り替わります。(注記:P0は通常の動作状態であり、P3は消費電力の低い状態です)

Combo PHY が任意の関数に使用されていない場合、PHY が最低消費電力状態にあることを確認するために、カーネル DTS の対応する USB 3.0 コントローラーと PHY ノードを無効にすることをお勧めします。 DTSの設定方法は、RK356x USB DTS のセクションを参照してください。

### 2.2 RK3566 USB 2.0 OTGのマイクロBインターフェイス ハードウェア回路 {#22-rk3566-usb-20-otg-micro-b-interface-hardware-circuit}

RK3566 USB 2.0 OTG Micro-B インターフェースのハードウェア回路は、図2-6～2-8で示されており、他のRockchipプラットフォームのSDKに見られる一般的な USB 2.0 OTG回路設計と似ています。 そのため、回路設計の原則は、ここに詳しくありません。 3ポイントは注意を必要とします:

1. DP/DMは、DP/DMの応力/電位放電抵抗を高めるために、2.2Ω抵抗でシリーズに接続する必要があります。

2. USB デバイス 動的プラグ検出と充電型検出機能が必要な場合は、VBUSDET ピンは USB マイクロ インターフェイスに接続する必要があります。

3. USBデバイス動的プラグ検出と充電タイプの検出機能が不要の場合、VBUSDETピンを3.3Vに固定するか、フローティングを放置する(3.3Vまで引き出すことをお勧めします)。 RK356xのSmomrom USBの関係はVBUSDETの信号の検出に頼りにないので、VBUSDETピンが浮遊している場合でも、Massrom USBは正常に動作し、ファームウェアをダウンロードすることができます。

![オリジナルテクニカルフィギュア7、英語PDFページ12](/docs/rockchip-rk356x-usb/assets/en-p012-figure-01.webp)

※オリジナルテクニカルフィギュア7、英語PDF12*

図2-6 RK3566 USB2.0 OTGピン

![オリジナルテクニカルフィギュア8、英語PDFページ12](/docs/rockchip-rk356x-usb/assets/en-p012-figure-02.webp)

※オリジナルテクニカルフィギュア8、英語PDF12*

図2-7 RK3566 USB2.0 OTGマイクロBインターフェイス

![オリジナルテクニカルフィギュア9、英語PDF13ページ](/docs/rockchip-rk356x-usb/assets/en-p013-figure-01.webp)

※オリジナルテクニカルフィギュア9、英語PDF13*

図2-8 RK3566 USB2.0 OTG VBUSとOTG_ID制御回路

### 2.3 RK3566 USB 2.0 OTGのタイプCインターフェイス ハードウェア回路 {#23-rk3566-usb-20-otg-type-c-interface-hardware-circuitry}

#### 2.3.1 RK3566のタイプC USB 2.0だけハードウェア回路の設計[PD無し] {#231-rk3566-type-c-usb-20-only-hardware-circuit-designno-pd}

RK3566 Type-C USB2 のハードウェア回路設計は図2-9から2-11にだけ示されます。 この回路設計の特徴は:

1. USB 2.0 OTGモード検出および自動切換えのためのサポート;

2. 電源タイプC PD(電源)のサポートなし

3. 外部の Type-C コントローラーチップ、ハードウェアコストを節約する必要はありません。この回路設計では、Type-C インターフェイスの DP1/DM1 と DP2/DM2 は、RK3566 チップの USB_OTG0_DP/USB_OTG0_DM に直接接続され、Type-C プラグの方向を検出する必要性を除去します。 回路設計の重要なポイントは、図2-11で参照されるように、CC1/CC2によって、UFP/DFPタイプ(USBデバイス/ホストモードに相当する)を検出することです。 CCの検出回路の設計原則はUSBのタイプCの指定[1]の文書の3.5.2 USBタイプCのための設計仕様に基づいてUSB 2.0標準-Aケーブル アセンブリおよびUSB 3.1に3.6.1 USBタイプCです 標準Aの受容器のアダプター アセンブリ:

1. USB 2.0 標準 A ケーブル、USB Type-C プラグの Pin A5 (CC) への Type-C は抵抗器 Rp (56 kΩ ± 5%) によって VBUS に接続されます;

2. USB 3.1 標準 A 受容体、Pin A5 (CC) への Type-C は GND に接続されます

抵抗器による Rd (5.1 kΩ ± 20%);

![オリジナルテクニカルフィギュア10、英語PDF14ページ](/docs/rockchip-rk356x-usb/assets/en-p014-figure-01.webp)

※オリジナルテクニカルフィギュア10、英語PDF14*

図2-9 RK3566 USB2.0 OTGピン

![オリジナルテクニカルフィギュア11、英語PDFページ14](/docs/rockchip-rk356x-usb/assets/en-p014-figure-02.webp)

※オリジナルテクニカルフィギュア11、英語PDF14*

図2-10 RK3566 USB 2.0 OTGタイプCインターフェイス

![オリジナルテクニカルフィギュア12、英語PDF14ページ](/assets/localized/figures/en/99bf24fc0e061ec6e54d.webp)

※オリジナルテクニカルフィギュア12、英語PDF14*

図2-11 RK3566 USB 2.0 OTGタイプC CC検出回路ノート:

1. RK3566の破片のUSB_OTG0_IDの内部のプルアップの電圧は、155Kオームの内部のプルアップの抵抗器が付いている1.8Vです;

2. Type-CからUSB 2.0 Standard-A プラグケーブルが差し込まれると、ケーブルの CC ラインは VBUS 5V まで弱く引き込まれ、USB_OTG0_ID が高水準であることを保証します。そのため、USB 2.0 OTG はデバイスモードで動作します。

3. Type-CからUSB 2.0 Standard-A Receptacleケーブルが差し込まれると、ケーブルのCCラインはGNDに弱く引き下げられ、USB_OTG0_IDも低レベルに引き込まれるので、USB 2.0 OTGスイッチはID割込みに基づいてホストモードに切り替えます。

#### 2.3.2 RK3566のタイプC USB 2.0 + PDハードウェア回路 {#232-rk3566-type-c-usb-20--pd-hardware-circuit}

RK3566 Type-C USB2 + PD のハードウェア回路設計は図2-12から2-14で示されます。 この回路設計の特徴は下記のものを含んでいます:

1. USB 2.0 OTGモード検出および自動切換えのためのサポート;

2. 電源タイプC PD(送電)のサポート

3. Type-C 用の外部コントローラーチップの要求

4. タイプC VBUS 5Vの電圧調整回路のための条件(PDの高圧現在の充満を支えるため);

![オリジナルテクニカルフィギュア13、英語PDFページ15](/docs/rockchip-rk356x-usb/assets/en-p015-figure-01.webp)

※オリジナルテクニカルフィギュア13、英語PDF15*

図2-12 RK3566 Type-C USB 2.0 + PDインターフェイス

![オリジナルテクニカルフィギュア14、英語PDFページ15](/docs/rockchip-rk356x-usb/assets/en-p015-figure-02.webp)

※オリジナルテクニカルフィギュア14、英語PDF15*

図2-13 RK3566タイプC FUSB302回路

![オリジナルテクニカルフィギュア15、英語PDF16ページ](/docs/rockchip-rk356x-usb/assets/en-p016-figure-01.webp)

※オリジナルテクニカルフィギュア15、英語PDF16*

図2-14 RK3566タイプC VBUS 5Vの電圧規則回路

### 2.4 RK356x USB 2.0 のホストのタイプ A インターフェイス ハードウェア回路 {#24-rk356x-usb-20-host-type-a-interface-hardware-circuit}

RK356x USB 2.0 ホストタイプ A インターフェイスのハードウェア回路は、他の Rockchip プラットフォームの SDK で見つかった一般的な USB 2.0 ホスト回路設計と同様に、図 2-15 と 2-16 に示されています。 そのため、回路設計の原則は、ここに詳しくありません。 USB 2.0ホストが製品に使用されていない場合は、USB 2.0ホストPHYの電源を切断することをお勧めします。 特定の方法については、セクションRK356x USB 2.0 PHYsの電源およびパワー消費量制御および図5の回路設計を参照してください。

![オリジナルテクニカルフィギュア16、英語PDFページ16](/docs/rockchip-rk356x-usb/assets/en-p016-figure-02.webp)

※オリジナルテクニカルフィギュア16、英語PDF16*

図2-15 RK356x USB 2.0ホストピン

![オリジナルテクニカルフィギュア17、英語PDF17ページ](/docs/rockchip-rk356x-usb/assets/en-p017-figure-01.webp)

※オリジナルテクニカルフィギュア17、英語PDF17*

図2-16 RK356x USB 2.0ホストインターフェイス

### 2.5 RK3568 USB 3.0 OTGのタイプAインターフェイス ハードウェア回路 {#25-rk3568-usb-30-otg-type-a-interface-hardware-circuit}

RK3568 USB 3.0 OTG Type-A のインターフェース回路設計は図2-17から2-19に示されています。 この回路設計の利点は、マイクロUSB 3.0と比較してサイズが小さく、USB周辺機器を接続するのに便利です。 しかしながら、欠点はUSB3_OTG0_IDの検出をサポートしていないため、OTGホストモードへのハードウェア自動切り替えをサポートできないことです。 モード切換は、RK356x USB OTGモード切替コマンドで参照されるスイッチコマンドでソフトウェアを介して行わなければなりません。 通常の状況下では、USB 3.0 OTG は OTG モードでデフォルトで設定され、PC に接続されたとき、USB ドライバーはデバイスモードへの自動切り替えをサポートしています。 USB周辺機器(USBフラッシュドライブなど)が接続する必要がある場合は、ソフトウェアを介してホストモードに強制的に切り替える必要があります。 ホストモードからデバイスモードへ切り替える際、ソフトウェアの電源スイッチも必要です。 USB 3.0周辺機器(USB 3.0メカニカルハードドライブやUSB 3.0カメラなど)が高電流要件であることを指摘すべきです。 そのため、ホストモードでUSB 3.0 OTGが動作する場合、図2-19に示すように、VBUS供給電流が1A以上に達することを確認する必要があります。 パワーチップSY6280AACは、出力電流を1.446 Aに制限するように構成され、ほとんどのUSB 3.0周辺機器の現在の要件を満たしています。 注意を払うには4つのポイントがあります。

1. DP/DMはそれぞれ2.2Ω抵抗器が付いているシリーズでDP/DMの圧力/電気回路保護機能を高めるために接続されなければなりません;

2. USBデバイス用の動的プラグ検出と充電タイプの検出機能がサポートされる場合、VBUSDETピンはUSB Type-Aインターフェイスに接続する必要があります。

3. USBデバイス用の動的プラグ検出と充電タイプの検出機能が不要の場合、3.3VまたはフローティングでVBUSDETピンを固定しておくことは許可されていません(3.3Vまで引き出すことをお勧めします)。 RK356xのSmomrom USBの関係はVBUSDETの信号の検出に頼りにないので、VBUSDETピンが浮いている場合でも、Massrom USBは正常に動作し、ファームウェアをダウンロードすることができます。

4. USB3_OTG0_IDは使用しません、従ってそれは1.8Vに内部で引っ張られた破片が付いている浮遊する残ることができます;

![オリジナルテクニカルフィギュア18、英語PDF 18ページ](/docs/rockchip-rk356x-usb/assets/en-p018-figure-01.webp)

※オリジナルテクニカルフィギュア18、英語PDF18*

図2-17 RK3568 USB 3.0 OTGピン

![オリジナルテクニカルフィギュア19、英語PDF 18ページ](/docs/rockchip-rk356x-usb/assets/en-p018-figure-02.webp)

*オリジナルテクニカルフィギュア19、英語PDF 18*

図2-18 RK3568 USB 3.0 OTGタイプAインターフェイス

![オリジナルテクニカルフィギュア20、英語PDFページ19](/docs/rockchip-rk356x-usb/assets/en-p019-figure-01.webp)

※オリジナルテクニカルフィギュア20、英語PDF19ページ*

図2-19 RK3568 USB 3.0 OTG VBUSおよびOTG IDの制御回路

### 2.6 RK3568 USB 3.0 OTGのタイプCインターフェイス ハードウェア回路 {#26-rk3568-usb-30-otg-type-c-interface-hardware-circuitry}

とりあえず RK3568 SDK は USB 3.0 OTG Type-C インターフェイスのハードウェア参照回路を提供していません。 開発者がこのインターフェイスをサポートしたい場合は、USB 3.1スイッチチップ(など)を追加する必要があります。 FUSB340 )およびCCの通信用チップ(のような) FUSB302 ) 間の RK3568 USB 3.0 OTGおよびType-Cインターフェイス。

### 2.7 RK356x USB 3.0のHOSTのタイプAインターフェイス ハードウェア回路 {#27-rk356x-usb-30-host-type-a-interface-hardware-circuit}

RK3566/RK3568 USB 3.0 HOST Type-Aインターフェイスのハードウェア回路は、従来のセクションで説明するRK3568 USB 3.0 OTGタイプ-Aインターフェイスハードウェア回路と同じです。違いは、RK3566/RK3568 USB 3.0 HOSTはVBBETピンとIDピンを欠きます。 設計検討のため、RK3568 USB 3.0 OTGのタイプ Aインターフェイス ハードウェア回路を参照してください。

![オリジナルテクニカルフィギュア21、英語PDFページ20](/docs/rockchip-rk356x-usb/assets/en-p020-figure-01.webp)

※オリジナルテクニカルフィギュア21、英語PDF 20ページ*

図2-20 RK356x USB3.0 HOST1ピン

![オリジナルテクニカルフィギュア22、英語PDFページ20](/docs/rockchip-rk356x-usb/assets/en-p020-figure-02.webp)

※オリジナルテクニカルフィギュア22、英語PDF20*

図2-21 RK356x USB3.0 HOST1タイプ-Aインターフェイス

![オリジナルテクニカルフィギュア23、英語PDFページ20](/docs/rockchip-rk356x-usb/assets/en-p020-figure-03.webp)

*オリジナルテクニカルフィギュア23、英語PDF20*

図2-22 RK356x USB3.0 HOST1 VBUSの制御回路

## 3. . RK356x USB DTSの設定 {#3-rk356x-usb-dts-configuration}

RK356x USBハードウェア回路は、その多様性、特に柔軟で可変的なUSB OTGポートハードウェア回路、および複雑なUSB 3.0 / SATA / QSGMIIコンボPHY多重化関係によって特徴付けられます。 そのため、開発者はハードウェア回路設計を理解し、USB関連のコントローラーとPHY DTSノードを正しく構成することを推奨します。 USB コントローラーと PHY のドライバーを詳細にすることなく、USB DTS の設定方法を中心に説明します。 開発者がUSBコントローラーとPHYの詳細な設計を理解する必要がある場合は、SDK[2]のUSB Developerガイドを参照してください。

### 3.1 RK3568 USBのコントローラーおよびPHY DTSIのノード {#31-rk3568-usb-controller-and-phy-dtsi-nodes}

RK3568 USB コントローラーと PHY の DTS の詳細な設定方法は、カーネルのドキュメンテーション[4]~[10]を参照してください。 次のコードは、DTSI の USB コントローラーと PHY に関連するメインノードです。

```text
/* USB 3.0 OTG/SATA Combo PHY_0 */
combphy0_us: phy@fe820000 {
        compatible = "rockchip,rk3568-naneng-combphy";
        reg = <0x0 0xfe820000 0x0 0x100>;
        #phy-cells = <1>;
        clocks = <&pmucru CLK_PCIEPHY0_REF>, <&cru PCLK_PIPEPHY0>,
                 <&cru PCLK_PIPE>;
        clock-names = "refclk", "apbclk", "pipe_clk";
        assigned-clocks = <&pmucru CLK_PCIEPHY0_REF>;
        assigned-clock-rates = <24000000>;
        resets = <&cru SRST_P_PIPEPHY0>, <&cru SRST_PIPEPHY0>;
        reset-names = "combphy-apb", "combphy";
        rockchip,pipe-grf = <&pipegrf>;
        rockchip,pipe-phy-grf = <&pipe_phy_grf0>;
        status = "disabled";
};
/* USB 3.0 Host/SATA/QSGMII Combo PHY_1 */
combphy1_usq: phy@fe830000 {
        compatible = "rockchip,rk3568-naneng-combphy";
        reg = <0x0 0xfe830000 0x0 0x100>;
        #phy-cells = <1>;
        clocks = <&pmucru CLK_PCIEPHY1_REF>, <&cru PCLK_PIPEPHY1>,
                 <&cru PCLK_PIPE>;
        clock-names = "refclk", "apbclk", "pipe_clk";
        assigned-clocks = <&pmucru CLK_PCIEPHY1_REF>;
        assigned-clock-rates = <24000000>;
        resets = <&cru SRST_P_PIPEPHY1>, <&cru SRST_PIPEPHY1>;
        reset-names = "combphy-apb", "combphy";
        rockchip,pipe-grf = <&pipegrf>;
        rockchip,pipe-phy-grf = <&pipe_phy_grf1>;
        status = "disabled";
};
/* USB OTG/USB Host_1 USB 2.0 Comb PHY_0 */
usb2phy0: usb2-phy@fe8a0000 {
        compatible = "rockchip,rk3568-usb2phy";
        reg = <0x0 0xfe8a0000 0x0 0x10000>;
        interrupts = <GIC_SPI 135 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&pmucru CLK_USBPHY0_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        assigned-clocks = <&cru USB480M>;
        assigned-clock-parents = <&usb2phy0>;
        clock-output-names = "usb480m_phy";
        rockchip,usbgrf = <&usb2phy0_grf>;
        status = "disabled";

        u2phy0_host: host-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        u2phy0_otg: otg-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};
/* USB Host_1/USB Host_2 USB 2.0 Comb PHY_0 */
usb2phy1: usb2-phy@fe8b0000 {
        compatible = "rockchip,rk3568-usb2phy";
        reg = <0x0 0xfe8b0000 0x0 0x10000>;
        interrupts = <GIC_SPI 136 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&pmucru CLK_USBPHY1_REF>;
        clock-names = "phyclk";
        #clock-cells = <0>;
        rockchip,usbgrf = <&usb2phy1_grf>;
        status = "disabled";

        u2phy1_host: host-port {
                #phy-cells = <0>;
                status = "disabled";
        };

        u2phy1_otg: otg-port {
                #phy-cells = <0>;
                status = "disabled";
        };
};
/* USB 3.0 OTG controller */
usbdrd30: usbdrd {
        compatible = "rockchip,rk3568-dwc3", "rockchip,rk3399-dwc3";
        clocks = <&cru CLK_USB3OTG0_REF>, <&cru CLK_USB3OTG0_SUSPEND>,
                 <&cru ACLK_USB3OTG0>, <&cru PCLK_PIPE>;
        clock-names = "ref_clk", "suspend_clk",
                      "bus_clk", "pipe_clk";
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        status = "disabled";

        usbdrd_dwc3: dwc3@fcc00000 {
                compatible = "snps,dwc3";
                reg = <0x0 0xfcc00000 0x0 0x400000>;
                interrupts = <GIC_SPI 169 IRQ_TYPE_LEVEL_HIGH>;
                dr_mode = "otg";
                phys = <&u2phy0_otg>, <&combphy0_us PHY_TYPE_USB3>;
                phy-names = "usb2-phy", "usb3-phy";
                phy_type = "utmi_wide";
                power-domains = <&power RK3568_PD_PIPE>;
                resets = <&cru SRST_USB3OTG0>;
                reset-names = "usb3-otg";
                snps,dis_enblslpm_quirk;
                snps,dis-u1-entry-quirk;
                snps,dis-u2-entry-quirk;
                snps,dis-u2-freeclk-exists-quirk;
                snps,dis-del-phy-power-chg-quirk;
                snps,dis-tx-ipgap-linecheck-quirk;
                snps,dis_rxdet_inp3_quirk;
                snps,xhci-trb-ent-quirk;
                status = "disabled";
        };
};
/* USB 3.0 Host_1 controller */
usbhost30: usbhost {
        compatible = "rockchip,rk3568-dwc3", "rockchip,rk3399-dwc3";
        clocks = <&cru CLK_USB3OTG1_REF>, <&cru CLK_USB3OTG1_SUSPEND>,
                 <&cru ACLK_USB3OTG1>, <&cru PCLK_PIPE>;
        clock-names = "ref_clk", "suspend_clk",
                      "bus_clk", "pipe_clk";
        #address-cells = <2>;
        #size-cells = <2>;
        ranges;
        status = "disabled";

        usbhost_dwc3: dwc3@fd000000 {
                compatible = "snps,dwc3";
                reg = <0x0 0xfd000000 0x0 0x400000>;
                interrupts = <GIC_SPI 170 IRQ_TYPE_LEVEL_HIGH>;
                dr_mode = "host";
                phys = <&u2phy0_host>, <&combphy1_usq PHY_TYPE_USB3>;
                phy-names = "usb2-phy", "usb3-phy";
                phy_type = "utmi_wide";
                power-domains = <&power RK3568_PD_PIPE>;
                resets = <&cru SRST_USB3OTG1>;
                reset-names = "usb3-host";
                snps,dis_enblslpm_quirk;
                snps,dis-u2-freeclk-exists-quirk;
                snps,dis-del-phy-power-chg-quirk;
                snps,dis-tx-ipgap-linecheck-quirk;
                snps,dis_rxdet_inp3_quirk;
                snps,xhci-trb-ent-quirk;
                status = "disabled";
        };
};
/* USB 2.0 Host_2 EHCI controller for high speed */
usb_host0_ehci: usb@fd800000 {
        compatible = "generic-ehci";
        reg = <0x0 0xfd800000 0x0 0x40000>;
        interrupts = <GIC_SPI 130 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST0>, <&cru HCLK_USB2HOST0_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_otg>;
        phy-names = "usb2-phy";
        status = "disabled";
};
/* USB 2.0 Host_2 OHCI controller for full/low speed */
usb_host0_ohci: usb@fd840000 {
        compatible = "generic-ohci";
        reg = <0x0 0xfd840000 0x0 0x40000>;
        interrupts = <GIC_SPI 131 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST0>, <&cru HCLK_USB2HOST0_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_otg>;
        phy-names = "usb2-phy";
        status = "disabled";
};
/* USB 2.0 Host_3 EHCI controller for high speed */
usb_host1_ehci: usb@fd880000 {
        compatible = "generic-ehci";
        reg = <0x0 0xfd880000 0x0 0x40000>;
        interrupts = <GIC_SPI 133 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST1>, <&cru HCLK_USB2HOST1_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_host>;
        phy-names = "usb2-phy";
        status = "disabled";
};
/* USB 2.0 Host_3 OHCI controller for full/low speed */
usb_host1_ohci: usb@fd8c0000 {
        compatible = "generic-ohci";
        reg = <0x0 0xfd8c0000 0x0 0x40000>;
        interrupts = <GIC_SPI 134 IRQ_TYPE_LEVEL_HIGH>;
        clocks = <&cru HCLK_USB2HOST1>, <&cru HCLK_USB2HOST1_ARB>,
                 <&cru PCLK_USB>, <&usb2phy1>;
        clock-names = "usbhost", "arbiter", "pclk", "utmi";
        phys = <&u2phy1_host>;
        phy-names = "usb2-phy";
        status = "disabled";
};
```

### 3.2 RK3568 USB 3.0 OTGからUSB 2.0のみの構成 {#32-rk3568-usb-30-otg-to-usb-20-only-configuration}

USB 3.0 OTGのUSB 3.0 PHYは、Comb PHY_0をSATA_0コントローラーで共有します。 Comb PHY_0 が SATA_0 用に構成されている場合は、USB 3.0 OTG は USB 2.0 でのみ動作する必要があります。 対応する DTS の設定は、次の通りです(コントローラと PHY ドライバーの変更は必要ありません)。

```text
&usbdrd_dwc3 {
        phys = <&u2phy0_otg>; /* Configure the phys property to reference only the USB 2.0
phy node */
        phy-names = "usb2-phy";
        extcon = <&usb2phy0>;
        maximum-speed = "high-speed"; /* Configure the dwc3 controller to support up to high
speed */
        snps,dis_u2_susphy_quirk; /* Configure the dwc3 controller to not support automatic
suspend of usb2 phy */
        snps,usb2-lpm-disable; /* Configure the dwc3 host mode to not support LPM
functionality */
};

&combphy0_us {
        rockchip,dis-u3otg0-port; /* Configure the dwc3_0 controller to support up to high
speed */
        status = "okay";
};

&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the PHY's dynamic entry into
suspend mode, improving USB hot-plug stability */
        status = "okay";
};
```

### 3.3 RK356x USB 3.0はUSB 2.0だけ構成にホストします {#33-rk356x-usb-30-host-to-usb-20-only-configuration}

USB 3.0ホストのUSB 3.0 PHYは、コームPHY_1とSATA_1 / QSGMIIコントローラーを共有しています。 Comb PHY_1 が SATA_1 または QSGMII 用に構成されている場合は、USB 3.0 ホストは USB 2.0 でのみ動作する必要があります。 対応する DTS の設定は、次の通りです(コントローラと PHY ドライバーの変更は必要ありません)。

```text
&usbhost_dwc3 {
        phys = <&u2phy0_host>; /* Configure the phys property to reference only the USB 2.0
PHY node */
        phy-names = "usb2-phy";
        maximum-speed = "high-speed"; /* Configure the dwc3 controller to support up to high
speed */
        snps,dis_u2_susphy_quirk; /* Configure the dwc3 controller to not support automatic
suspend of USB2 PHY */
        snps,usb2-lpm-disable; /* Configure the dwc3 host mode to not support LPM
functionality */
        status = "okay";
};

&combphy1_usq {
        rockchip,dis-u3otg1-port; /* Configure the dwc3_1 controller to support up to high
speed */
        status = "okay";
};
```

### 3.4 RK356xのタイプC USB DTSの構成 {#34-rk356x-type-c-usb-dts-configuration}

一般的なRK356xタイプC設計スキームには、次の5種類が含まれます。

1. RK3566タイプC USB 2.0だけ;

2. RK3568タイプC USB 2.0だけ;

3. RK3566のタイプC USB 2.0 + PD;

4. RK3568のタイプC USB 2.0 + PD;

5. RK3568 Type-C USB 3.0 + PD; スキーム1と2のために、ハードウェア回路は、セクションRK3566 Type-C USB 2.0のみハードウェア回路設計[PDなし]を参照することができます。これは、CCからOTG_IDまでのハードウェア変換回路を採用し、チップによるOTGモードを内部的に検出する原則は、マイクロUSBインターフェイスと同じです。 そのため、方式1と2用のUSB DTS設定は、一般的なRK356x OTGマイクロUSB /Type-Aインターフェース設計を参照することができます。 方式3および4では、ハードウェア回路は、外部のType-Cコントローラーチップを使用してPD通信をサポートするRK3566 Type-C USB 2.0 + PDハードウェア回路を参照できます。 これらの2つのスキームのUSB DTS構成は、基本的に同じです。 本セクションでは、USB DTS の設定方法(RK3566 Type-C USB 2.0 + PD)の説明をしています。 スキーム4は、RK3568 USB 3.0 OTGからUSB 2.0のみの構成を参照する必要があります。このベースでUSB 3.0のみ動作するようにUSBコントローラーを設定できます。 スキーム5では、RK3568 USB3 PHYがType-C前後の切り替えをサポートしていないことを考慮して、ハードウェア回路に2つの外部チップを追加する必要があります。すなわち、USB3スイッチチップ(FUSB340など)とType-Cコントローラチップ(FUSB302など)。 Type-C コントローラーチップの DTS 構成は、USB 3.1 スイッチチップの制御がハードウェアスキーム選択に基づいて開発される必要がある間、方式 3 と 4 を参照できます。

#### 3.4.1 Linux-4.19 RK3566のタイプC USB 2.0 + FUSB302 DTSの構成 {#341-linux-419-rk3566-type-c-usb-20--fusb302-dts-configuration}

Linux-4.19 カーネルは、FUSB302 ドライバーの 2 つのセットをサポートしています。つまり、drivers/mfd/fusb302.c [Legacy] drivers/usb/typec/tcpm/fusb302.c [New] レガシードライバを使用する Linux-4.19 SDK のデフォルトでは、rockchip_defconfig は、対応するドライバー構成 CONFIG_FUSB_30X を有効にしました。 RK3399プラットフォームで量産・量産を行なっており、優先的にご使用いただくことをお勧めします。 新規ドライバが使用される場合は、Linux を参照してください。

4.19 RK3566 Type-C USB 2.0 + HUSB311 DTS 設定で、カーネルタイプC TCPMシリーズパッチを更新します。 レガシーFUSB302ドライバの適応を例にとらえ、Linux-4.19 DTSのリファレンス構成は以下の通りです。

```text
/* Modify according to the actual hardware design of FUSB302 I2C */
&i2cx {
        fusb0: fusb30x@22 { /* Configure hardware information of FUSB302 chip */
                compatible = "fairchild,fusb302";
                reg = <0x22>;
                pinctrl-names = "default";
                pinctrl-0 = <&fusb0_int>;
                int-n-gpios = <&gpiox RK_Pxx GPIO_ACTIVE_HIGH>; /* Modify according to the
actual connected GPIO of FUSB302 INT */
                vbus-5v-gpios = <&gpiox RK_Pxx GPIO_ACTIVE_HIGH>; /* Modify according to the
actual connected GPIO of Type-C VBUS */
                status = "okay";
        };
};

/* Enable USB2.0 PHY */
&usb2phy0 {
        status = "okay";
        extcon = <&fusb0>; /* Configure extcon property to receive Type-C DRD notifier from
FUSB302 driver */
};

/* Enable USB2.0 PHY OTG port */
&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the dynamic suspend function of
PHY to improve USB hot-plug stability */
        status = "okay";
};

/* Enable parent node of USB3 controller */
&usbdrd30 {
        status = "okay";
};

/* Enable child node of USB3 controller */
&usbdrd_dwc3 {
        extcon = <&fusb0>; /* Configure extcon property to receive Type-C DRD notifier from
FUSB302 driver */
        status = "okay";
};

&pinctrl {
         fusb30x { /* Configure interrupt and vbus gpio pinctrl for FUSB302 driver */
                fusb0_int: fusb0-int {
                        rockchip,pins = <gpiox RK_Pxx RK_FUNC_GPIO &pcfg_pull_up>,
                                        <gpiox RK_Pxx RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };
};
```

#### 3.4.2 Linux-4.19 RK3566のタイプC USB 2.0 + HUSB311 DTSの構成 {#342-linux-419-rk3566-type-c-usb-20--husb311-dts-configuration}

RK3568 用の最新の Linux-4.19 カーネルは、既に Type-C コントローラーチップ HUSB311 と ET7303 をサポートしています。 HUSB311とET7303の両方が同じI2Cデバイスアドレスを持つことを考えると、DTS構成は基本的に同じで、ノード名と「互換性のある」属性のみが変更される必要があります。 そのため、説明の一例としてHUSB311を使用します。 HUSB311とET7303チップは、カーネル型CドライバTCPMフレームワークに基づいており、開発-4.19から最新のコードと同期するためにLinux-4.19を必要とする。 完全なカーネルコードを同期させることができない場合は、少なくとも次のディレクトリは同期する必要があります。

```text
kernel/include/linux/usb
kernel/drivers/usb/typec
kernel/drivers/usb/dwc3
```

さらに、以下のパッチを手動で更新します。

```text
0001-usb-typec-tcpm-add-vdm-retry-mechanism.patch
0002-arm64-rockchip_defconfig-enable-tcpm-and-husb311-and.patch
```

資料ダウンロードは、下記よりお願いいたします。 RK356x_Linux -4.19_TypeC- HUSB311-ET7303 -修正のための参考デザイン"。 リンクをダウンロード: https://redmine.rockchip.com.cn/documents/113 適応を取ること HUSB311 ドライバー RK3566 たとえば、Linux-4.19 DTS リファレンス設定は次のようになります。

```text
/* Include necessary header files */
#include "dt-bindings/usb/pd.h"

/* Optional configuration for hardware solutions where vbus is controlled through gpio */
vcc_otg_vbus: otg-vbus-regulator {
        compatible = "regulator-fixed";
        gpio = <&gpiox RK_PXX GPIO_ACTIVE_HIGH>; /* Modify according to the actual GPIO
connected to Type-C VBUS */
        pinctrl-names = "default";
        pinctrl-0 = <&otg_vbus_drv>;
        regulator-name = "vcc_otg_vbus";
        regulator-min-microvolt = <5000000>;
        regulator-max-microvolt = <5000000>;
        enable-active-high;
};

/* Modify according to the actual hardware design of HUSB311 I2C */
&i2cx {
        /* For et7303, change to usbc0: et7303@4e */
        usbc0: husb311@4e {
                /* For et7303, compatible = "etek,et7303"*/
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                /* Modify according to the actual GPIO connected to HUSB311 INT */
                interrupt-parent = <&gpiox>;
                interrupts = <X IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&husb311_int>;
                /*
                 * vbus configuration
                 * If vbus is controlled through gpio, then vbus-supply = <&vcc_otg_vbus>
configuration is needed;
                 * If vbus is output by RK817/RK818/bq25700/other charge ic, then no vbus-
supply = <&vcc_otg_vbus> configuration is needed;
                 */
                vbus-supply = <&vcc_otg_vbus>;
                status = "okay";

                usb_con: connector {
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        /*
                         * source-pdos: PDO_FIXED(voltage(mV), current(mA),
PDO_FIXED_USB_COMM)
                         * When the motherboard acts as Source, the list of voltage/current
that the motherboard vbus can output; for RK platform, use default values
                         */
                        source-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /*
                         * sink-pdos: <PDO_FIXED(voltage(mV), current(mA),
PDO_FIXED_USB_COMM)>
                         * When the motherboard acts as Sink, the list of voltage/current
that the motherboard can support.
                         * If there is a PD fast-charging requirement, sink-pdos
configuration depends on the maximum voltage/current of charger ic charging input and the
motherboard's endurance
                         * If the voltage is too high, it may burn the motherboard;
communicate with the hardware engineer for this detail.
                         * Below is the configuration for the maximum charging
voltage(20v)/current(3A) supported by the motherboard; modify according to hardware design
and actual requirements.
                         * For example, if the motherboard only supports a maximum charging
voltage(12v)/current(3A), remove 15v/3A and 20V/3A.
                         */
                        sink-pdos = <PDO_FIXED(5000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(9000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(12000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(15000, 3000, PDO_FIXED_USB_COMM)
                                     PDO_FIXED(20000, 3000, PDO_FIXED_USB_COMM)>;
                         /* If there is no PD fast-charging requirement, the sink-pdos
configuration can be as follows. */
                        sink-pdos = <PDO_FIXED(5000, 2000, PDO_FIXED_USB_COMM)>;
                        /* Charging power(op-sink-microwatt) = max_vol(mV) * max_cur(mA),
use default */
                        op-sink-microwatt = <10000000>;
                };
        };
};

&pinctrl {
        husb311 {
                husb311_int: husb311-int {
                        rockchip,pins = <X RK_PXX RK_FUNC_GPIO &pcfg_pull_up>;
                };
        };

        usb {
                otg_vbus_drv: otg-vbus-drv {
                        /* Optional, if there is no vcc_otg_vbus, this configuration is not
needed */
                        rockchip,pins = <RK_XX RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Enable PMIC */
bq25700: bq25700@6b {
        compatible = "ti,bq25703";
        reg = <0x6b>;
        extcon = <&usbc0>; /* Configure extcon property to receive TCPM driver's PD notifier
*/
        ......
};

/* Enable USB2.0 PHY */
&u2phy0 {
        status = "okay";
        extcon = <&usbc0>; /* Configure extcon property to receive TCPM driver's Type-C DRD
notifier */
};
/* Enable USB2.0 PHY OTG port */
&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the PHY's dynamic suspend
function to improve USB hot-plug stability */
        status = "okay";
};

/* Enable USB3 controller parent node */
&usbdrd30 {
        status = "okay";
};

/* Enable USB3 controller child node */
&usbdrd_dwc3 {
        status = "okay";
        extcon = <&usbc0>; /* Configure extcon property to receive TCPM driver's Type-C DRD
notifier */
};
```

RK817/RK818/bq25700および他のPMICs DTSの構成指示によって制御されるUSB VBUS

```text
/* rk818 */
rk818: pmic@1c {
        extcon = <&usbc0>;
};

/* rk817 */
rk817: pmic@20 {
        charger {
                extcon = <&usbc0>;
        };
};

/* bq25700 */
bq25700: bq25700@09 {
        extcon = <&usbc0>;
};
```

#### 3.4.3 Linux-5.10 RK3566のタイプC USB 2.0 + FUSB302 DTSの構成 {#343-linux-510-rk3566-type-c-usb-20--fusb302-dts-configuration}

Linux-5.10 Type-C ドライバーは標準の TCPM フレームワークを採用しており、Linux-4.19 以降カーネルバージョンの最も重要な違いは、Linux-5.10 Type-C ドライバーがリモートエンドポイントのメカニズムとコールバック関数の登録を使用して、以前の extcon メカニズムを置き換えることです。 そのため、Linux-5.10 Type-C に関連する DTS 構成では、"extcon" プロパティは不要です。 RK3566ドライバのFUSB302アダプタを例に、Linuxのリファレンス構成-

5.10 DTS は次の通りです:

```text
/* Configure VBUS gpio regulator for Type-C USB Host mode VBUS 5V output control */
vbus_typec: vbus-typec-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpiox RK_PXX GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_typec0_en>;
        regulator-name = "vbus_typec";
        vin-supply = <&vcc5v0_sys>;
};

/* Configure FUSB302 chip hardware information */
&i2cX { /* Modify according to the actual hardware design of FUSB302 I2C */
        usbc0: fusb302@22 {
                compatible = "fcs,fusb302";
                reg = <0x22>;
                interrupt-parent = <&gpix>; /* Modify according to the actual GPIO
connection of FUSB302 INT */
                interrupts = <RK_PXX IRQ_TYPE_LEVEL_LOW>;
                pinctrl-names = "default";
                pinctrl-0 = <&usbc0_int>;
                vbus-supply = <&vbus_typec>;
                status = "okay";

                ports {
                        #address-cells = <1>;
                        #size-cells = <0>;
                        /* Used to associate USB controllers to implement USB role switching
functionality */
                        port@0 {
                                reg = <0>;
                                usbc0_role_sw: endpoint@0 {
                                        remote-endpoint = <&dwc3_role_switch>;
                                };
                        };
                };

                usb_con: connector { /* Used to describe PD protocol-related information */
                        compatible = "usb-c-connector";
                        label = "USB-C";
                        data-role = "dual";
                        power-role = "dual";
                        try-power-role = "sink";
                        op-sink-microwatt = <1000000>;
                        sink-pdos =
                                <PDO_FIXED(5000, 2500, PDO_FIXED_USB_COMM)>;
                        source-pdos =
                                <PDO_FIXED(5000, 1500, PDO_FIXED_USB_COMM)>;
                };
        };
};

/* Enable Type-C0 USB2.0 PHY */
&u2phy0 {
        status = "okay";
};

&u2phy0_otg {
        rockchip,dis-u2-susphy; /* Optional, used to disable the PHY's dynamic suspend entry
feature, improving USB hot-plug stability */
        status = "okay";
};

/* Enable USB3 controller parent node */
&usbdrd30 {
        status = "okay";
};

/* Enable USB3 controller child node */
&usbdrd_dwc3 {
        status = "okay";
        usb-role-switch; /* Used to enable DWC3 driver to register USB Role Switch callback
functions */
        port {
                #address-cells = <1>;
                #size-cells = <0>;
                dwc3_role_switch: endpoint@0 {
                        reg = <0>;
                        remote-endpoint = <&usbc0_role_sw>; /* Associate with FUSB302 to
implement USB role switching functionality */
                };
        };
};

&pinctrl {
        usb-typec {
                usbc0_int: usbc0-int { /* Configure FUSB302 driver's interrupt gpio pinctrl
*/
                        rockchip,pins = <X RK_PXX RK_FUNC_GPIO &pcfg_pull_up>;
                };

                vcc5v0_typec0_en: vcc5v0-typec0-en { /* Configure FUSB302 driver's VBUS gpio
pinctrl */
                        rockchip,pins =
                                <X RK_PXX RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};
```

#### 3.4.4 Linux-5.10 RK3566のタイプC USB 2.0 + HUSB311 DTSの構成 {#344-linux-510-rk3566-type-c-usb-20--husb311-dts-configuration}

FUSB302の破片をHUSB311の破片に取り替え、単にLinux-5.10 RK3566のタイプC USBに基づいて変更して下さい

2.0 + FUSB302 DTSの構成。 変更を参照してください。

```text
/* Configure the external Type-C controller chip HUSB311 */
&i2cx {
        usbc0: husb311@4e {
                compatible = "hynetek,husb311";
                reg = <0x4e>;
                ......
        };
};
```

### 3.5 USB VBUS の設定 {#35-usb-vbus-configuration}

RockchipプラットフォームのUSB VBUS制御回路は、主に3つのスキーム[3]を持っています。

1. GPIOを使用して、電源レギュレータ出力Vbus 5V供給電圧を制御する。

2. PMIC (RK809/RK817/RK818のような)を使用してVbus 5Vの電源電圧を出力します;

3. 電源をオンにした後、ハードウェアは、ソフトウェア制御の必要性のないVbus 5V供給電圧を直接出力します。一般的にUSBホストインターフェースで使用されます。 RK356x SDKは、主に最初のスキームを使用しており、RK3568 EVBのVBUS構成のOTGおよびHOSTポートを例として使用しています。

```text
vcc5v0_host: vcc5v0-host-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpio0 RK_PA6 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_host_en>;
        regulator-name = "vcc5v0_host";
        regulator-always-on; /* Host Vbus is always powered, so the configuration attribute
is regulator-always-on */
};

vcc5v0_otg: vcc5v0-otg-regulator {
        compatible = "regulator-fixed";
        enable-active-high;
        gpio = <&gpio0 RK_PA5 GPIO_ACTIVE_HIGH>;
        pinctrl-names = "default";
        pinctrl-0 = <&vcc5v0_otg_en>;
        regulator-name = "vcc5v0_otg";
};

&pinctrl {
        usb {
                vcc5v0_host_en: vcc5v0-host-en {
                        rockchip,pins = <0 RK_PA6 RK_FUNC_GPIO &pcfg_pull_none>;
                };

                vcc5v0_otg_en: vcc5v0-otg-en {
                        rockchip,pins = <0 RK_PA5 RK_FUNC_GPIO &pcfg_pull_none>;
                };
        };
};

/* Note: The host controls the vbus attribute as phy-supply */
&u2phy0_host {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};

/* Note: The otg controls the vbus attribute as vbus-supply */
&u2phy0_otg {
        vbus-supply = <&vcc5v0_otg>;
        status = "okay";
};

&u2phy1_host {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};

&u2phy1_otg {
        phy-supply = <&vcc5v0_host>;
        status = "okay";
};
```

### 3.6 Linux USB DT の設定の検討 {#36-considerations-for-linux-usb-dt-configuration}

#### 3.6.1 USB DT 説明の重要な属性 {#361-important-attributes-of-usb-dt-explanation}

##### 3.6.1.1 USB 3.1 コントローラーDT のプロパティ {#3611-usb-31-controller-dt-properties}

1. "snps,dis_rxdet_inp3_quirk": P3 の状態の受信機の検出(Rx-detect)機能を無効にするために使用される RK356x USB 3.1 コントローラーのユニークなプロパティ。 このプロパティを追加した後、受信機の検出を実行すると、USB3 PHY状態はP3からP2に切り替え、受信機の検出(30usについて)が完了すると、PHY状態はP3に戻ります。 このプロパティは、認識できないUSB3ドライブで互換性の問題を解決できます。

2. "snps,dis_u2_susphy_quirk": USB2 PHYを自動的に中断しないためにUSB 3.1コントローラーを構成します。 USB 3.1 が USB 2.0 として使用を余儀なくされるシナリオでは、このプロパティーを追加する必要があります。そうしないと、異常な USB2 の機能につながる可能性があります。 他のシナリオでは、このプロパティを追加するとUSBの機能に影響を与えませんが、USB自動サスペンドシナリオで消費電力を増加させます。

3. "snps,usb2-lpm-disable": USB2 LPM機能を無効にするためにUSB 3.1コントローラーを設定してください。 USB 3.1 が USB 2.0 として使用を余儀なくされるシナリオでは、このプロパティは USB2 LPM をサポートしていない USB ドライブと互換性があるように追加する必要があります。

4. 「usb-role-switch」: Linux-5.10 と USB 物理的なインターフェイスが標準の Type-C インターフェイス (PD コントローラーチップ付き) の場合のみ、dr_mode プロパティは "otg" として構成する必要があります。 dr_mode が "otg" モードにない場合は、「usb-role-switch」を設定しないでください。

5. "extcon": 主な機能の1つは、ハードウェアに適したOTGモードを動的に切り替えることです

USBマイクロインターフェイスやType-Aインタフェースなどの非標準のType-Cインタフェース(PDコントローラーチップ付き)と、コントローラがOTGモードで設定されているソリューションでは、OTGモードの動的切り替えを実現しています。

##### 3.6.1.2 USB2 PHY DTのプロパティ {#3612-usb2-phy-dt-properties}

1. "vbus-supply" と "phy-supply": どちらのプロパティも、5V VBUS 出力を制御するために使用されますが、異なる使用シナリオがあります。 VBUS の動的な切り替えをサポートする OTG ポートに "vbus-supply" が使用されます。 VBUS 5V は、システム電力が稼働した後に常に VBUS が点灯する USB2 HOST ポートに使用されます。

2. "rockchip,vbus-always-on": VBUS が常に動力を与えられた OTG インターフェイスにこのプロパティが使用されます。 このプロパティを追加すると、認識されていないUSBデバイス(USB ADBなど)で問題が解決できます。 しかし、USB2 PHYのオートサスペンド機能も無効になり、USB2 PHYの動的ランタイムパワー消費量が増加します。

3. 「ロックチップ、dis-u2-susphy」は、USB2 PHYドライバーの機能を動的にサスペンションモードに入る機能を無効にします。 これはUSB 2.0で主にUSBのコントローラーにUSB2 PHYの出力クロックを維持するために解決だけ使用されます。

##### 3.6.1.3 USB 3.0/SATA/QSGMIIのコンボファイDTの特性 {#3613-usb-30sataqsgmii-combophy-dt-properties}

1. "rockchip,dis-u3otg0-port":USB3_OTG0のUSB3ルートポートを無効化し、USB3_OTG0がUSB 2.0を使用する余儀なくされるシナリオに使用されます。

2. 「ロックチップ、dis-u3otg1-port」:USB3_HOST1のUSB3ルートポートを無効化し、USB3_HOST1がUSB 2.0を使用強制的に使用しているシナリオに使用されます。

## 4. . RK356x USB OTGモード切替コマンド {#4-rk356x-usb-otg-mode-switching-commands}

RK356x SDKは、USB 2.0/3.0 OTGをホストモードまたはソフトウェアメソッドを介してPeripheralモードに切り替えるサポートで、USBハードウェア回路のOTG IDピンレベルまたはType-Cインタフェースに依存します。 Linux-4.19/5.10 USB OTGモード 切り替えコマンド (Legacy)

```text
#1.Force host mode
  echo host > /sys/devices/platform/fe8a0000.usb2-phy/otg_mode
#2.Force peripheral mode
  echo peripheral > /sys/devices/platform/fe8a0000.usb2-phy/otg_mode
#3.Force otg mode
  echo otg > /sys/devices/platform/fe8a0000.usb2-phy/otg_mode
```

Linux-5.10 カーネルの新しい切り替えコマンド

```text
#1.Force host mode
  echo host > /sys/kernel/debug/usb/fcc00000.usb/mode
#2.Force peripheral mode
  echo device > /sys/kernel/debug/usb/fcc00000.usb/mode
```

Note: Linux-5.10 カーネルに追加された新しい切り替えコマンドは、古い切り替えコマンドの使用制限をアドレス化できます(これは、USB DTS の "extcon" 属性の正しい設定に依存します)。

## 5. .. タイプCコントローラーチップサポートリスト {#5-type-c-controller-chip-support-list}

表5-1型Cコントローラーチップサポートリスト

| タイプCのコントローラーの破片 モデル | Linux-4.4 の | Linux-4.19 の特長 | Linux-5.10 | 説明 |
| --- | --- | --- | --- | --- |
| FUSB302 | サポートされています | サポートされています | サポートされています | RKプラットフォームで最も一般的に使用される |
| ET7301B | サポートされています | サポートされています | サポートされています | FUSB302note1のハードウェアおよびソフトウェアと十分に互換性がある |
| ET7303 | サポートされていません | サポートされています | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはRT1711note2に非常に類似しました |
| HUSB311 | サポートされていません | サポートされています | サポートされています | FUSB302と互換性のあるハードウェアを優先的に使用することをお勧めしますが、ソフトウェアドライバは互換性ノート3ではありません |
| RT1711H | サポートされていません | サポートされています | サポートされています | FUSB302、ソフトウェア ドライバーと互換性があるハードウェアはET7303note4に非常に類似しました |
| ANX7411 | サポートされていません | サポートされていません | デバッグ | RK3588 の進歩の適応 |
| WUSB3801 | SDK は、一部のプロジェクトで使用されていません | サポートされていません | サポートされていません | 単一線通信機構、高い誤差率は安定した通信を保証することができません。 |

注意1.

Linux-4.4 は TCPM ソフトウェアフレームワークをサポートしていません。そのため、FUSB302/ET7301B のみ対応可能です。 ハードウェアやソフトウェアを変更することなく、直接交換することができます。Linux-4.19/5.10は、TCPMソフトウェアフレームワークとTCPCIプロトコルをサポートし、TCPCI規格(例えば、ET7303/HUSB311/RT1711H)に基づいて設計されたすべてのタイプCコントローラチップと理論的に互換性があります。注2。 小規模なパッケージET7303(現在、大型パッケージを提供していない元の工場が既にRKプラットフォームで検証されていないことを理解しています)。 カーネルは、CONFIG_TYPEC_ET7303を別々に有効化し、詳細なDTS設定は、セクションLinux-4.19 RK3566 Type-C USBを参照してください

2.0 + HUSB311 DTS 構成と Linux-5.10 RK3566 Type-C USB 2.0 + HUSB311 DTS 設定、HUSB311 と ET7303 の I2C デバイスアドレスが 0x4E であるので、DTS の設定は基本的に同じです。ノード名と互換性のある = "etek,et7303" 属性のみ変更する必要があります。注記3. カーネルは、CONFIG_TYPEC_HUSB311を別々に有効化し、詳細なDTS設定は、セクションLinux-4.19 RK3566タイプC USB 2.0 + HUSB311 DTSの構成とLinux-を参照してください

5.10 RK3566のタイプC USB 2.0 + HUSB311 DTSの構成。注4。 RT1711HはFUSB302/ET7303と互換性があるハードウェアであり、ソフトウェア ドライバーはET7303に非常に類似しています。 カーネルはCONFIG_TYPEC_RT1711Hを別々に有効化し、DTS構成は基本的にHUSB311/ET7303と同じで、I2Cデバイスは0x4Eであると同時に、ノード名と互換性のある= "richtek,rt1711h"属性は変更する必要があります。

## 6. .. リファレンス {#6-references}

1. 普遍的なシリアル バス タイプC ケーブルおよびコネクターの指定

2. Rockchip開発者ガイド USB CN

3. RockchipRK3399開発者ガイドUSB CN

4. kernel/Documentation/devicetree/bindings/usb/generic.txt

5. kernel/Documentation/devicetree/bindings/usb/dwc3.txt

6. カーネル/ドキュメント/デバイスツリー/バインド/usb/rockchip、dwc3.txt

7. kernel/Documentation/devicetree/bindings/usb/usb-ehci.txt

8. kernel/Documentation/devicetree/bindings/usb/usb-ohci.txt

9. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-naneng-combphy.txt

10. kernel/Documentation/devicetree/bindings/phy/phy-rockchip-inno-usb2.txt

{% endraw %}
